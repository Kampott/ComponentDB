# Database and integrity model

## Data model (SQLAlchemy)

The authoritative ORM models are under `postgres/python_core/src/models/` (also mirrored under `backend/app/models/`). Core tables:

### `types` (`Type`)

- `id` PK (indexed)
- `name` (string, required)
- `parent_id` FK -> `types.id` (nullable, `ondelete=SET NULL`)
- `root_id` (int, required, indexed)
- nested-set/index fields: `tin` (int, indexed), `tout` (int, indexed), `tree_size` (int, default 0)
- relationships: self `parent/children`, `properties` (`PropertyType`), `objects` (`Object`), `event_type_links` (`EventTypeType`)

### `objects` (`Object`)

- `id` PK
- `name` (nullable string)
- `type_id` FK -> `types.id` (`ondelete=SET NULL`, indexed)
- `parent_id` FK -> `objects.id` (`SET NULL`)
- `root_id` (required, indexed), `tin/tout/tree_size` (indexed/defaulted)
- index: `ix_objects_root_tin_tout(root_id, tin, tout)`
- relationships: type, self parent/children, properties (`Property`), instances (`Instance`)

### `instances` (`Instance`)

- `id` PK
- `name` (nullable string)
- `object_id` FK -> `objects.id` (`SET NULL`, indexed)
- `parent_id` FK -> `instances.id` (`SET NULL`)
- `root_id` (required, indexed), `tin/tout/tree_size` (indexed/defaulted)
- `is_active` (bool, default `True`, non-null)
- indexes: `ix_instances_root_tin_tout`, `ix_instances_tin_tout_tree_size(tin,tout,tree_size)`, `ix_instances_root_parent_id(root_id,parent_id)`
- relationships: object, self parent/children, instance_properties, events

### Related core tables

- `property_types`: property definitions attached to a `Type` (`type_id`, `name`, `is_static`).
- `properties`: values attached to an `Object` (`object_id`, `property_id` -> `property_types.id`, `value`).
- `instance_properties`: values attached to an `Instance` (`instance_id`, `property_type_id`, `value`).

### Events / replacements

- `event_types` (`name` unique, `counts_as_failure` bool default false)
- `event_types_types` association table (`event_type_id`, `type_id`) with uniqueness constraint
- `events` (`event_type_id`, `instance_id`, `info` JSON, `timestamp` timestamptz)
- `replacements` association (`event_id` PK/FK, `new_instance_id` PK/FK unique) linking an event to a replacement instance

### Auth / access control

- `users` (UUID PK, email unique indexed, password hash, active flag, timestamps, JSON `settings`)
- `roles`, `permissions` (`name` unique), M2M `user_roles`, `role_permissions`
- `refresh_tokens` (JTI hash stored as `token_hash`, revoked/replaced/expires metadata)
- hierarchical access tables (composite PKs): `user_instance_access`, `user_object_access`, `user_type_access` with `root_id`, `can_read`, `can_write`

### Integrity / logging

- `integrity_snapshots`: `scope_type` (`types|objects|instances` by usage), `root_id`, `root_hash` (bytes), `created_at`, optional `changed_by_user_id`; unique `(scope_type, root_id, created_at)` and index on `(scope_type, root_id, created_at)`.
- `integrity_checks`: `started_at`, `reason` (`manual`/`automatic` as used), `started_by_user_id`, `is_valid`, `invalid_trees` JSONB.
- Log DB model: `logs` table (`Logs`) with request/user/action/resource/details/timing fields.

## Nested-set tree behavior

### Stored fields

`Types`, `Objects`, and `Instances` all store `parent_id`, `root_id`, `tin`, `tout`, and `tree_size`.

### Recalculation algorithm (`backend/app/crud/core/dfs.py`)

`recalculate_tree(session, model, root_id)`:

1. Loads nodes where `model.root_id == root_id OR model.id == root_id`.
2. Builds `node_by_id` and `children_map` (only children whose parent is present in the loaded set).
3. Traverses iteratively with an explicit stack of `(node_id, visited)` starting at `(root_id, False)`.
4. On first visit (`visited == False`): assigns `tin = timer`, increments timer, pushes `(node_id, True)`, then pushes children in reverse order.
5. On second visit (`visited == True`): assigns `tout = timer`, increments timer, sets `tree_size = 1 + sum(size_map[child.id] or 1 for children)`, stores `size_map`.
6. Calls `session.flush()` (no commit).

Implications / complexity (from implementation):

- Time: O(n) for a tree with `n` loaded nodes (each node pushed/popped twice; child aggregation uses already computed child sizes).
- Memory: O(n) for maps/stack.
- Traversal order is DFS pre-order by current `children_map` order; children are pushed in reverse so the first child in the list is visited first.

### Where recalculation is used

- `types.create_type`: for child type, flushes then recalculates parent/root tree and writes integrity snapshot; for root, pre-allocates ID via sequence and sets `tin=0,tout=1,tree_size=1`.
- `objects.create_object` / `instances.create_instance`: insert node, set `root_id` (parent root or self for root), flush, write integrity snapshot, recalculate tree, commit.
- updates (`update_type/object/instance`): default field update then recalculate + integrity snapshot.
- delete: delete node, flush, recalculate if not root, update integrity snapshot, commit.
- move (`move_type/object/instance`): validates target exists, rejects moving into own subtree by checking `new_parent.root_id == node_id`, rewrites `root_id` for the moved subtree (`tin/tout` range in old root), sets new `parent_id`, recalculates new root and old root (if different), writes snapshots for affected roots.

### Subtree / ancestor queries

`get_*_subtree` and `get_*_ancestors` use nested-set ranges (`tin/tout`) scoped by `root_id` and order by `tin`. Subtree includes the node itself; ancestors exclude the node itself.

## Integrity hash / snapshot model

Implementation: `backend/app/services/integrity_service.py` and hooks in `backend/app/services/integrity_hooks.py`.

### Canonicalization / hashing

- `_normalize_value`:
  - `None -> "null"`
  - bool -> `"true"/"false"`
  - int/float -> `str(value)`
  - datetime -> UTC ISO format (`astimezone(timezone.utc).isoformat()`)
  - UUID -> `str(value)`
  - dict/list -> JSON with `sort_keys=True`, separators `(",", ":")`, `ensure_ascii=False`
  - other -> `str(value)`
- `_canonical_bytes(scope, fields)` builds `scope|k=v|...` with keys sorted lexicographically and UTF-8 encodes.
- `_hash_record` = SHA-256 of canonical bytes.
- `_hash_collection(scope, items)` = SHA-256 over `"{scope}|count={len(items)}|"` followed by each item's record hash bytes in the provided order.

### Tree hash (Merkle-style)

`_tree_hash(...)` computes a root hash by DFS:

- selects root node id (from root children/root id match).
- for each node, computes `SHA256(node_payload_hash + concat(child_hashes_in_order))`.
- memoizes by node id.
- returns `None` for empty root children / missing rows.

This is a Merkle-style/hash-tree construction over the hierarchy: each node hash includes its own payload hash and child subtree hashes. It is not labeled as a blockchain/Merkle-proof API; the code exposes root hashes and snapshots.

### Scope payloads

- `types`: each node payload includes `id,name,parent_id,root_id`; rows ordered by `tin asc, id asc`; children sorted by `(tin, id)`.
- `objects`: object payload includes `id,name,type_id,parent_id,root_id`; also includes hash collection of object properties (`id,property_id,value,object_id`) ordered by `(object_id, property_id, id)`.
- `instances`: instance payload includes `id,name,object_id,parent_id,root_id,is_active`; includes hash collection of instance properties (`id,value,instance_id,property_type_id`) ordered by `(instance_id, property_type_id, id)`.

`tin/tout/tree_size` are not included in canonical payloads.

### Snapshot/check APIs

- `POST /integrity/bootstrap-missing-snapshots` (superuser-only): creates snapshots for roots missing snapshots.
- `GET /integrity/check-integrity` (superuser-only): computes current root hash and compares to latest snapshot per root; records `IntegrityChecks` row with `manual` reason and returns summary/mismatches.
- `POST /integrity/rebuild-snapshot` (superuser-only): recomputes and stores snapshot for a specific root.
- `POST /integrity/rebuild-all-snapshots` (superuser-only): recomputes and stores snapshots for all roots in selected scope(s).
- Debug router: `POST /debug/` creates a type without integrity rehash/snapshot (`create_type_no_rehash`) and requires super permission/root-type permission checks.

### Automatic checks

`periodic_integrity_check()` runs one check at startup and then every `INTEGRITY_CHECK_INTERVAL_HOURS` (default 24). It logs results to stdout.

## Migrations / bootstrap

- Alembic config: `postgres/python_core/alembic.ini` and `alembic_logs.ini`.
- Migrations present:
  - `bc9bfa17a1c5_init.py` (initial schema)
  - `320032c93d31_add_integrity.py` (integrity tables)
  - `7627532ab174_add_idx.py`
  - `0656961bc4b0_added_indeces.py`
  - logs migration: `alembic_logs/versions/b0801e22ffa9_create_db.py`
- Bootstrap script: `python -m scripts.init_db` (runs `seed_permissions()` then `seed_superuser()`).
- `scripts/seed_permissions.py` reads `permissions.json` and inserts missing permissions.
- `scripts/seed_superuser.py` requires `SUPERUSER_EMAIL` and `SUPERUSER_PASSWORD` env vars; creates `SUPER_PERMISSION`, `SUPER_USER` role, links them, creates superuser if missing.

Compose `db-init` runs: `alembic -c postgres/python_core/alembic.ini upgrade head && alembic -c postgres/python_core/alembic_logs.ini upgrade head && python -m scripts.init_db`.
