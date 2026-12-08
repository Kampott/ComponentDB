# Architecture

## Components

### Backend (`backend/`)

- Entrypoint: `backend/app/main.py` creates `FastAPI()` and registers routers.
- Runtime model: async FastAPI + async SQLAlchemy (`create_async_engine`, `async_sessionmaker`) against PostgreSQL.
- Data stores:
  - Main DB: `DATABASE_URL` (default in settings: `postgresql+asyncpg://postgres:postgres@localhost:5432/main`).
  - Log DB: `LOG_DATABASE_URL` (default: `postgresql+asyncpg://postgres:postgres@localhost:5433/logging`).
- Startup (`lifespan`):
  - creates/verifies log DB connectivity (`_ensure_log_db_connection` retries every `LOG_RECONNECT_INTERVAL_SECONDS` until `stop_event` is set).
  - starts a background log worker task (`app.logging.log_worker.worker`) consuming `app.state.log_queue`.
  - starts a periodic integrity check task (`periodic_integrity_check`) using a separate async session maker.
- Shutdown: signals stop event, cancels log worker and integrity tasks.
- Middleware: CORS (`allow_origins=["*"]`, credentials enabled, all methods/headers) and `logging_middleware` that enqueues request log records when a route sets `request.state.log_context`.

### Frontend (`frontend/`)

- React + TypeScript SPA built with Vite (`frontend/package.json`, `vite.config.ts`).
- Runtime API access is through `frontend/src/Rest/AxiosClient.ts`.
- Service selection (`frontend/src/Rest/Services/Services.ts`):
  - `VITE_SERVICES_PROVIDER=mock` uses in-memory mock services.
  - otherwise uses REST services against `VITE_API_BASE_URL` and refresh endpoint `${VITE_API_BASE_URL}/auth/refresh`.
- The frontend is served in Docker by building with Node and serving `dist/` via `serve` on port 3000 (`frontend/Dockerfile`, `compose.yaml`).

### pg_backuper (`pg_backuper/`)

- Standalone C++17 gRPC server (`pg_backuper/Source/Main/main.cpp`).
- Loads YAML config (`config::YamlConfigParser<config::Config>`), creates storage/runtime objects, then serves gRPC on `grpc.host:grpc.port`.
- Core runtime objects:
  - `SqliteBackupDataStore` for templates/schedules/backup records.
  - `LocalFileStorage` for backup working/ready directories.
  - `ActiveBackupManager` for in-memory active backup state.
  - `BackupCoordinator` for starting full physical backups.
  - `ScheduleManager` for due scheduled backups.
- Backup implementation is physical PostgreSQL backup via `pg_basebackup` (`FullPhysicalBackup`).

### Reliability calculator (`reliability_calculator/`)

- Standalone C++20 executable (`reliability_calculator` target).
- `main.cpp` generates fake data using `fake_generators` and calculates reliability metrics with `ReliabilityCalculator`.
- It writes `fake_dataset_events.csv` and prints per-root/per-component results to stdout.
- No network service, DB connection, Compose wiring, or gRPC integration is present in the checked-in code.

## Compose topology (`compose.yaml`)

| Service | Role | Ports / notes |
|---|---|---|
| `db` | Main PostgreSQL (`postgres:18.3`). Mounts init script `postgres/init_scripts/create_replication_user.sh`. | Internal 5432 in network; no host port published. |
| `log_db` | Logging PostgreSQL (`postgres:18.3`). | Host `${LOG_POSTGRES_PORT:-5433}` -> container 5432. |
| `pgadmin` | pgAdmin UI. | `${PGADMIN_PORT}` -> 80. |
| `backend` | FastAPI app (`uvicorn app.main:app`). Depends on `db`, `log_db`, `pg_backuper`. | `${BACKEND_PORT}` -> 8000. |
| `db-init` | One-shot init/migration container (`alembic ... upgrade head && python -m scripts.init_db`). | No port; `restart: "no"`. |
| `frontend` | Built SPA served by `serve`. | `${FRONTEND_PORT}` -> 3000. |
| `pg_backuper` | Backup gRPC service. | `${PG_BACKUPER_PORT}` -> 4040. Mounts `./pg_backuper/config.composee.example.yaml` as `/app/config.yaml`, plus `pg_backuper_data` and `pg_backuper_storage`. |
| `backend-test` | Pytest runner container (profile `test`). | No published port; profile-only. |

Compose also defines a `migrate` service in `scripts/README.md` context? No: checked-in `compose.yaml` defines the services above; migration/init is performed by `db-init` and scripts. (Do not assume extra services.)

## Communication paths

```mermaid
flowchart LR
    Browser[Browser] --> Frontend[Frontend SPA :3000]
    Frontend -->|HTTP/JSON + Bearer JWT\nVITE_API_BASE_URL| Backend[FastAPI backend :8000]
    Backend -->|asyncpg SQLAlchemy\nDATABASE_URL| MainDB[(PostgreSQL db)]
    Backend -->|asyncpg SQLAlchemy\nLOG_DATABASE_URL| LogDB[(PostgreSQL log_db)]
    Backend -->|gRPC\nPG_BACKUPER_GRPC_HOST:PORT| PgBackuper[pg_backuper gRPC :4040]
    PgBackuper -->|pg_basebackup replication connection| MainDB
    PgBackuper -->|SQLite metadata| BackupMeta[(backups.sqlite)]
    PgBackuper -->|filesystem| BackupStorage[(backup storage root)]
    Reliability[Reliability calculator CLI] -->|stdout + CSV file| LocalOutput[local output]
```

Notes supported by code/config:

- Frontend -> backend is direct browser HTTP to `VITE_API_BASE_URL`; backend CORS allows all origins.
- Backend -> `pg_backuper` is optional at process start (backend starts even without it) but backup API calls use gRPC and return HTTP 503/502/504/500 on gRPC failures.
- `pg_backuper` is configured in Compose to connect to `db:5432` as `replicator` (see `pg_backuper/config.composee.example.yaml`).
- Reliability calculator is not connected to backend/frontend/DB by code.
