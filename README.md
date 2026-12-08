# ComponentDB

ComponentDB is a repository that combines a FastAPI/PostgreSQL backend, a React + TypeScript frontend, a standalone C++ reliability calculator, and a C++ `pg_backuper` gRPC service. The root `compose.yaml` defines local development/runtime services for the database stack, backend, frontend, and `pg_backuper`; the reliability calculator is a separate CMake project and is not wired into Compose.

## What is in this repository

- `backend/` — FastAPI application (`app.main:app`) with JWT auth, RBAC/permission checks, nested-set tree APIs for types/objects/instances, integrity snapshot/check endpoints, event tracking, and a backend integration client for `pg_backuper`.
- `postgres/python_core/` — shared SQLAlchemy models, Alembic migrations, and bootstrap scripts (`python -m scripts.init_db`, permission/superuser seeding).
- `frontend/` — React + TypeScript + Vite SPA. It can run against the real backend (`VITE_SERVICES_PROVIDER=rest`) or local mock services (`mock`).
- `pg_backuper/` — C++17 gRPC backup service using PostgreSQL `pg_basebackup`, SQLite metadata storage, local file storage, and an in-process schedule manager.
- `reliability_calculator/` — standalone C++20 program that generates fake component/event data and calculates reliability metrics to CSV.
- `protos/` and `pg_backuper/protos/` — gRPC/protobuf contracts used by backup/reliability components.
- `scripts/` — helper shell scripts for migrations/tests and Python stub generation for `pg_backuper` protos.

## Quick start (Docker Compose, local)

The checked-in Compose setup is the main local integration path. It uses root `.env` values and also expects `backend/.env` (the `backend` service uses `env_file: ./backend/.env`).

```powershell
Copy-Item .env.example .env
Copy-Item backend/.env.example backend/.env
Copy-Item frontend/.env.example frontend/.env
docker compose --env-file .env.example config
# Start services after reviewing/adjusting env files:
docker compose up --build -d
```

Default ports from `.env.example` / Compose:

- Frontend: `http://localhost:3000` (`FRONTEND_PORT`)
- Backend API / Swagger UI: `http://localhost:8000/docs` (`BACKEND_PORT`)
- pgAdmin: `http://localhost:5000` (`PGADMIN_PORT`)
- `pg_backuper` gRPC: `localhost:4040` (`PG_BACKUPER_PORT`, host-mapped)

Compose services defined in `compose.yaml`: `db`, `log_db`, `pgadmin`, `backend`, `db-init`, `frontend`, `pg_backuper`, and profile-only `backend-test`.

## Documentation

- [Docs index](docs/README.md)
- [Architecture](docs/architecture.md)
- [Backend](docs/backend.md)
- [Database and integrity model](docs/database-and-integrity.md)
- [Frontend](docs/frontend.md)
- [pg_backuper](docs/pg_backuper.md)
- [Reliability calculator](docs/reliability-calculator.md)
- [Development and verification](docs/development.md)

## Verification status (this documentation pass)

Commands were run from the repository root on Windows (see [Development and verification](docs/development.md) for full logs/context):

- `docker compose config --quiet` (without env file): **failed** because required Compose variables were unset.
- `docker compose --env-file .env.example config --quiet`: **failed** because `backend/.env` is required by `compose.yaml` (`env_file: ./backend/.env`).
- `cd frontend && npm run build`: **not runnable in this workspace** (`tsc` missing; `frontend/node_modules` not installed).
- `cd reliability_calculator && cmake -S . -B build_doccheck -G Ninja -DCMAKE_BUILD_TYPE=Release && cmake --build build_doccheck`: **passed** (configured and built with local MinGW/Ninja toolchain).
- `cd pg_backuper && cmake -S . -B build_doccheck -G Ninja -DCMAKE_BUILD_TYPE=Release`: **failed during configure** (`yaml-cpp` package config not found in the local environment).
