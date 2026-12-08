# pg_backuper

`pg_backuper` is a C++17 gRPC service for physical PostgreSQL backups. It is started as a standalone binary and is also wired into root `compose.yaml`.

## Runtime behavior

`Source/Main/main.cpp`:

1. Reads config path from argv[1], default `config.yaml`.
2. Parses YAML into `config::Config` via `YamlConfigParser`.
3. Ensures SQLite parent directory and storage root exist.
4. Constructs:
   - `SqliteBackupDataStore(sqlitePath)`
   - `LocalFileStorage(storageRoot)`
   - `ActiveBackupManager()`
   - `BackupCoordinator(..., FullPhysicalBackupOptions{.executablePath = pgBasebackupPath})`
   - `ScheduleManager(dataStore, startBackup callback)`
5. Cleans up orphan working backup directories found in storage (`listWorkingIds()` then `remove()` for each).
6. Starts schedule manager.
7. Starts gRPC server on `grpc.host:grpc.port` with insecure credentials and default health check service enabled.
8. Waits for server; stops schedule manager on exit.

## Configuration

`config::Config` (`Source/Config/Config.h`): required fields are `grpc`, `backup`, `databases`.

```yaml
grpc:
  host: 0.0.0.0
  port: 4040

backup:
  sqlitePath: data/backups.sqlite
  storageRoot: data/storage
  pgBasebackupPath: pg_basebackup

databases:
  main:
    schema: main
    user: postgres
    password: postgres
    host: localhost
    port: 5432
```

Notes:

- `databases` is a map keyed by database name (the gRPC/database API uses this key).
- `backup.pgBasebackupPath` is passed to `FullPhysicalBackup` as the executable path.
- Compose mounts `pg_backuper/config.composee.example.yaml` to `/app/config.yaml` and points to `db:5432` with user `replicator`.

## Backup model and storage

### Metadata (SQLite)

`SqliteBackupDataStore` stores:

- backup templates (`name`, `description`, `backup_type`, `included_tables`, `excluded_tables`, `create_time`)
- schedules (`template_id`, `database_name`, cron fields, next/last run, enabled, state)
- backups (`template_id`, `schedule_id`, `database_name`, type/status, times, paths, sizes, checksum, error, metadata, timestamps)

### File storage

`LocalFileStorage` manages:

- working directory: `<storageRoot>/working/backup_<id>`
- ready directory: `<storageRoot>/ready/backup_<id>`
- `markReady()` moves working -> ready
- `remove()` deletes working or ready directory
- `calculateChecksum()` computes SHA-256 over files in a ready backup directory (sorted by relative path, chunked reads)

## Backup execution

`BackupCoordinator`:

- validates database exists in config and template exists in datastore
- creates a backup DB record (`Queued`, start time now)
- creates `FullPhysicalBackup` active task and starts it
- tracks active backup by ID

`FullPhysicalBackup`:

- builds `pg_basebackup` args (`--pgdata`, `--host`, `--port`, `--username`, `--no-password`, `--progress`; adds `--wal-method=stream` when `includeWal` is true)
- runs process asynchronously and parses progress from stderr (`<int>%` patterns)
- on success: marks storage ready, computes total size and SHA-256 checksum, updates DB record as `Completed`
- on failure/cancel: updates DB record (`Failed`/`Cancelled`) and removes working directory

## Scheduler

`ScheduleManager` periodically:

- loads enabled schedules
- computes next run when missing
- starts due schedules via callback (`BackupCoordinator::startBackup`)
- updates `nextRunAt/lastRunAt`; on start failure disables schedule and stores error in `last_error`

Cron parsing/matching is implemented in `ScheduleManager.cpp` (custom parser; supports common cron fields including steps/ranges/lists/names/month-day names as implemented in code).

## gRPC API

Proto files: `pg_backuper/protos/*.proto` (also copied under root `protos/`).

Service: `BackupService` (`backup.proto`) with RPCs for:

- database listing
- template CRUD/list
- start/list/get/cancel/delete/verify backup
- schedule CRUD/list

`BackupGrpcService` maps domain/storage errors to gRPC statuses (`NOT_FOUND`, `INVALID_ARGUMENT`, `FAILED_PRECONDITION`, `INTERNAL`) and converts timestamps/durations/enums.

## Operational prerequisites (physical backup)

Physical backups depend on PostgreSQL replication/basebackup setup. See `pg_backuper/docs/postgres_backup_prerequisites.md` for the project-specific checklist (replication user, `pg_hba.conf`, WAL/sender settings, Docker/network caveats). The checked-in Compose config uses `replicator` credentials and mounts `postgres/init_scripts/create_replication_user.sh` into the main DB container.

## Build / generation notes

- CMake targets: `BackupProto`, `BackupLib`, `pg_backuper` (and tests under `BUILD_TESTING`).
- CMake presets exist (`debug`, `release`) and expect `VCPKG_ROOT` toolchain (`CMakePresets.json`).
- `generate_proto_files.sh` regenerates C++ gRPC sources into `Source/Grpc` and requires `protoc` and `grpc_cpp_plugin`.
- `scripts/generate_pg_backuper_python_stubs.sh` regenerates Python stubs used by the backend integration.

In this environment, `pg_backuper` CMake configure failed because `yaml-cpp` package configuration was not available locally.
