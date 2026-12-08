# Backend

## Application entrypoint

`backend/app/main.py`:

- Creates FastAPI app with custom `lifespan`.
- Configures CORS: `allow_origins=["*"]`, `allow_credentials=True`, `allow_methods=["*"]`, `allow_headers=["*"]`.
- Adds `logging_middleware` (`app.logging.middleware.logging_middleware`).
- Registers routers:
  - `test` (`/test`)
  - core: types/objects/instances/properties/property types/instance properties
  - core debug/data-manip routers
  - auth: auth/users/permissions/roles/user_roles/role_permissions and access routers
  - events: event types, event-types-types links, events, replacements
  - integrity
  - backup (`app.api.v1.backup.backups`)

## Configuration (`backend/app/core/config.py`)

Settings are loaded via `pydantic_settings.BaseSettings` from `.env`:

| Setting | Default | Notes |
|---|---:|---|
| `DATABASE_URL` | `postgresql+asyncpg://postgres:postgres@localhost:5432/main` | Main DB DSN used by async SQLAlchemy engine. |
| `LOG_DATABASE_URL` | `postgresql+asyncpg://postgres:postgres@localhost:5433/logging` | Log DB DSN. |
| `SECRET_KEY` | `super-secret-key` | JWT signing key (`backend/.env.example` uses placeholder). |
| `JWT_ALGORITHM` | `HS256` | JWT algorithm. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Access token lifetime. |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Refresh token lifetime. |
| `BACKEND_PORT` | `8000` | Declared setting; Compose also maps port. |
| `LOG_RECONNECT_INTERVAL_SECONDS` | `30` | Startup wait interval for log DB. |
| `PG_BACKUPER_GRPC_HOST` | `localhost` | Used only when `PG_BACKUPER_GRPC_TARGET` is empty. |
| `PG_BACKUPER_GRPC_PORT` | `4040` | Used only when target is empty. |
| `PG_BACKUPER_GRPC_TARGET` | empty | If set, takes precedence over host/port. |
| `PG_BACKUPER_GRPC_TIMEOUT_SECONDS` | `30.0` | gRPC request timeout. |
| `INTEGRITY_CHECK_INTERVAL_HOURS` | `24` | Periodic integrity check interval. |

## Authentication and permissions

### Token/auth flow

- `POST /auth/register` creates a user (`UserCreate`: email/password/settings). Route requires permission `register_user`.
- `POST /auth/login` authenticates credentials (`OAuth2PasswordRequestForm`) and returns access+refresh tokens; also sets `refresh_token` HttpOnly cookie (`secure=True`, `samesite="strict"`, max_age 7 days).
- `POST /auth/refresh` reads refresh token from cookie, verifies/rotates it, sets new cookie, returns access token.
- `POST /auth/logout` deletes refresh cookie.

JWTs are created by `app.core.security` (`create_access_token` / `create_refresh_token`) and decoded with `SECRET_KEY`/`JWT_ALGORITHM`.

### Permission model

- Global RBAC permissions are stored in `permissions` and linked to roles/users (`user_roles`, `role_permissions`).
- `SUPER_PERMISSION` bypasses normal permission checks in `_check_permission` and is used as global admin access in many endpoints.
- `user_is_superuser()` checks for role name `SUPER_USER` (used by hierarchical access checks).
- Role/permission management endpoints exist under `/roles`, `/permissions`, `/user_roles`, `/role_permissions`.

### Hierarchical access checks

Implemented in `backend/app/crud/auth/auth.py`:

- Type access: `user_type_access` by `root_id` (`can_read`/`can_write`).
- Object access: checks object root access OR related type root access.
- Instance access: checks instance root OR object root OR type root access.
- `SUPER_USER` role grants access in hierarchical checks.

List endpoints for types/objects/instances apply access filtering in-query (super permission sees all; otherwise allowed roots are queried and used as filters).

## API surface (high level)

The backend exposes REST endpoints under the registered routers. Main groups:

- `/test/*` test endpoints.
- `/types`, `/objects`, `/instances` CRUD + subtree/ancestors/move.
- `/properties`, `/property_types`, `/instanceproperties` CRUD/list/filter endpoints.
- `/data-manip/*` helper endpoints (root/tree data manipulation).
- `/auth/*`, `/users/*`, `/permissions/*`, `/roles/*`, `/user_roles/*`, `/role_permissions/*`.
- `/user_type_access/*`, `/user_object_access/*`, `/user_instance_access/*`.
- `/event_types/*`, `/event_types_types/*`, `/events/*`, `/replacements/*`.
- `/integrity/*` snapshot/check/rebuild operations.
- `/backup/*` backup databases/templates/jobs/schedules and verification.

For exact request/response schemas, use FastAPI OpenAPI (`/docs`) or source schemas in `backend/app/schemas/`.

## Backup integration (backend -> pg_backuper)

`backend/app/api/v1/backup/backups.py` exposes HTTP endpoints and delegates to `PgBackuperService` (`backend/app/integrations/pg_backuper/service.py`).

Behavior:

- gRPC target is resolved from settings (`PG_BACKUPER_GRPC_TARGET` or host+port).
- RPC errors are translated to HTTP errors:
  - `UNAVAILABLE` -> 503
  - `DEADLINE_EXCEEDED` -> 504
  - `INVALID_ARGUMENT` -> 400
  - `NOT_FOUND` -> 404
  - `FAILED_PRECONDITION` -> 409
  - others -> 502
- All backup endpoints require current user (`get_current_user`).

Exposed routes include:

- `GET /backup/databases`
- templates: `POST/GET/PATCH/DELETE /backup/templates...`
- jobs: `POST /backup/jobs`, `GET /backup/jobs`, `GET /backup/jobs/{backup_id}`, cancel/delete/verify
- schedules: `POST/GET/PATCH/DELETE /backup/schedules...`

## Logging

- Request log records are emitted by middleware only when route handlers set `request.state.log_context` (resource/action/details). The middleware enqueues a record to `app.state.log_queue`.
- `log_worker` batches records (`BATCH_SIZE=50`, timeout 2s) and writes via `create_logs_bulk`.
- On DB/log-worker write failure, it attempts fallback append to `/tmp/log_fallback.jsonl`.
- Log DB engine/session is separate (`LOG_DATABASE_URL`).

## Known code issue observed during documentation

`backend/app/api/v1/db/core/objects.py` calls:

```py
root_instance = await db_instances.create_instance_from_object_tree(session, object_id, current_user.id)
```

but `backend/app/crud/core/instances.py` defines:

```py
async def create_instance_from_object_tree(session: AsyncSession, object_root_id: int) -> Instances | None:
```

This signature mismatch was not modified during this documentation pass; behavior should be validated by tests/runtime before relying on this endpoint.
