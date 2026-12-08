# Development and verification

## Local prerequisites (from repo config)

- Docker / Docker Compose (for Compose workflow)
- Python 3.11+ (backend Docker uses Python 3.11; local Python 3.12 was available in this environment)
- Node.js + npm (frontend; Node 22 used in Dockerfile)
- CMake + C++ toolchain (for C++ components). `pg_backuper` also requires dependencies declared in `vcpkg.json` (`protobuf`, `grpc`, `gtest`, `sqlite3`, `yaml-cpp`).

## Docker Compose

Main files: `compose.yaml`, `.env.example`, `backend/.env.example`, `frontend/.env.example`, `pg_backuper/config.composee.example.yaml`.

Typical local setup:

```powershell
Copy-Item .env.example .env
Copy-Item backend/.env.example backend/.env
Copy-Item frontend/.env.example frontend/.env
docker compose up --build -d
```

Useful commands:

```powershell
docker compose config
docker compose --profile test up backend-test --abort-on-container-exit
docker compose down
```

Notes:

- `backend` service loads `./backend/.env` via `env_file`.
- `db-init` runs Alembic migrations (main + logs) and `python -m scripts.init_db`.
- `backend-test` runs `alembic ... upgrade heads && pytest tests/ -v` in a separate container/profile.

## Backend (local)

Install dependencies (example):

```powershell
python -m pip install -r backend/requirements.txt
python -m pip install -e postgres/python_core
```

Run API (after DB env is configured):

```powershell
cd backend
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Tests (from `backend/pytest.ini` / `backend/tests/README.md`): use an isolated test database. The test fixtures create/drop tables and truncate tables.

## Frontend

```powershell
cd frontend
npm install
npm run build
npm run dev
```

`VITE_SERVICES_PROVIDER=mock` uses mock services; `rest` mode uses `VITE_API_BASE_URL`.

## pg_backuper (C++)

Build (CMake presets require `VCPKG_ROOT` as configured in `CMakePresets.json`):

```powershell
cd pg_backuper
cmake --preset release
cmake --build --preset build-release
```

Manual config fallback used for local check:

```powershell
cmake -S . -B build_doccheck -G Ninja -DCMAKE_BUILD_TYPE=Release
```

Proto/stub generation scripts:

- `pg_backuper/generate_proto_files.sh` (requires `protoc` and `grpc_cpp_plugin`)
- `scripts/generate_pg_backuper_python_stubs.sh` (requires backend venv / grpc tools)

## Reliability calculator (C++)

```powershell
cd reliability_calculator
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

## Verification results (this pass)

Environment snapshot:

- Docker: `Docker version 29.9.3` / Compose `v5.7.0`
- Node: `v23.2.0`, npm `10.9.0`
- Python: `3.12.10`
- CMake: `3.29.3`, Ninja `1.12.1`
- C++ compiler available: MinGW `g++.exe` (`C:\Program Files\mingw64\bin\g++.exe`)
- `frontend/node_modules`: missing

Commands run:

| Command | Result | Notes |
|---|---|---|
| `docker compose config --quiet` | Failed (exit 1) | Compose emitted missing-variable warnings (`POSTGRES_*`, `LOG_POSTGRES_*`, `BACKEND_PORT`, `FRONTEND_PORT`, `PG_BACKUPER_PORT`, etc.) and `no port specified: :<empty>`. |
| `docker compose --env-file .env.example config --quiet` | Failed (exit 1) | Compose reported missing required env file `backend/.env` referenced by `compose.yaml`. |
| `cd frontend && npm run build` | Not runnable | `tsc` was not available in PATH in this environment and frontend dependencies were not installed (`frontend/node_modules` missing). |
| `cd reliability_calculator && cmake -S . -B build_doccheck -G Ninja -DCMAKE_BUILD_TYPE=Release` | Passed | Configured and generated build files with local MinGW toolchain. |
| `cd reliability_calculator && cmake --build build_doccheck` | Passed | Built `fake_generators` and `reliability_calculator.exe`. |
| `cd pg_backuper && cmake -S . -B build_doccheck -G Ninja -DCMAKE_BUILD_TYPE=Release` | Failed | Configure failed: could not find `yaml-cpp` package configuration (`yaml-cppConfig.cmake` / `yaml-cpp-config.cmake`). |

Not run (unverified):

- Backend pytest / integration tests (no isolated test DB was provisioned/started for this pass).
- Docker image builds / `docker compose up` runtime smoke.
- `pg_backuper` build with required dependencies installed (vcpkg/toolchain deps unavailable in this environment).
- Frontend runtime/dev server smoke.
- Backup restore/verification end-to-end against a real PostgreSQL replication setup.

## Code defects / risks found (not changed)

- `backend/app/api/v1/db/core/objects.py` calls `create_instance_from_object_tree(session, object_id, current_user.id)` but `backend/app/crud/core/instances.py` accepts `(session, object_root_id)` only. This is a signature mismatch.
- Root Compose workflow requires `backend/.env` because of `env_file: ./backend/.env`; using only `--env-file .env.example` is insufficient for `docker compose config`.
- Existing docs/comments in several files contain garbled non-ASCII text/mojibake; use code/config as source of truth.
