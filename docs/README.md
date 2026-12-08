# Documentation

This `docs/` set is derived from the current source code and configuration in the repository. When code and existing docs disagree, the code/config was treated as authoritative.

## Index

- [Architecture](architecture.md) — runtime topology, component boundaries, and communication paths.
- [Backend](backend.md) — FastAPI app structure, auth/permissions, API surface, logging, backup integration.
- [Database and integrity model](database-and-integrity.md) — schema, nested-set behavior, integrity hashing, migrations/bootstrap.
- [Frontend](frontend.md) — SPA structure, API client behavior, env vars, mock/REST modes.
- [pg_backuper](pg_backuper.md) — C++ gRPC backup service, config, storage, scheduler, runtime behavior.
- [Reliability calculator](reliability-calculator.md) — standalone C++ calculation model, inputs, outputs, assumptions.
- [Development and verification](development.md) — local commands, test/build checks, and verification results/caveats.

## Scope notes

- The repository does not contain a root CI workflow (`.github/workflows` is absent).
- `pg_backuper` is implemented and has a backend gRPC client, but it is a separate service with its own config/runtime contract.
- The reliability calculator is present as source/build targets; there is no Compose service for it.
- Backend automated tests exist (`backend/tests`), but they were not executed during this documentation pass.
