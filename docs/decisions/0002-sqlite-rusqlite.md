# ADR-0002: SQLite via rusqlite with hand-rolled migrations

Status: Accepted (2026-12-07)

## Context
The app needs local, single-user metadata storage with migrations and foreign keys. The
alternatives were `sqlx` (async, larger, compile-time query checking), `diesel` (ORM, heavy) and
`tauri-plugin-sql` (exposes SQL to the frontend, which we do not want).

## Decision
- `rusqlite` with the `bundled` feature, so that the SQLite version is the same on every machine.
- Migrations are embedded SQL files applied in order, tracked with `PRAGMA user_version`, each in a
  transaction. No migration library.
- On every connection: `PRAGMA foreign_keys = ON`, `journal_mode = WAL`, `busy_timeout`.
- The database lives in Tauri's `app_data_dir()` (`~/Library/Application Support/<identifier>/`).
- The database code lives in `knowledge-link-app` (ADR-0001). Access is synchronous, behind a
  `Mutex<Connection>` owned by the app services; Tauri state only holds a handle to those services.
  Tauri runs commands off the main thread, and the load is tiny.

## Schema notes (beyond the spec)
- `connections`: `UNIQUE(vault_id, destination_relative_path)` and `UNIQUE(vault_id, source_path)`.
  The second constraint prevents duplicate links from the same source into the same vault (kept
  deliberately: one source appears in one place per vault). Status
  has a CHECK constraint on the eight values. Paths are stored canonicalized.
- `vaults`: a partial unique index on `is_active WHERE is_active = 1` enforces a single active vault.
  The schema still allows several vaults.
- `projects.root_path`: UNIQUE. `connections.project_id`: `ON DELETE SET NULL`. Removing a project
  never removes links implicitly. The workflow removes links first, after confirmation.
- A `pending_operations` table (ADR-0005).
- Migrations are forward-only, with a documented manual rollback: restore the pre-migration backup
  copy, which the app writes before migrating.

## Consequences
The bundled SQLite adds compile time and binary size. Queries are not checked at compile time, so
repository tests cover them.
