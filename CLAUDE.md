# Knowledge Link Manager — project instructions

Local-first macOS desktop app (Tauri 2 + React/TypeScript + Rust + SQLite) that connects external
Markdown sources to an Obsidian vault with symbolic links. The original files stay where they are
and remain the source of truth.

Global engineering profiles in `~/.claude/rules/` apply. This file holds project-specific rules only.

## Resume here

Read these first, and only these, when starting a session:

1. `docs/development/current-context.md`: what exists now and the active stage
2. `docs/development/next-actions.md`: the next concrete steps
3. `docs/development/progress.md`: the stage checklist (read only the active stage)

Read `docs/architecture/*`, `docs/security/*` and `docs/decisions/*` only when the task touches them.

## Architecture (summary)

- `crates/knowledge-link-core/`: pure Rust library. Path validation, symlink create/remove/repair,
  health classification, discovery. **No Tauri, no SQLite, no frontend dependencies.**
- `crates/knowledge-link-app/` (planned): application services (workflows), SQLite persistence,
  reconciliation, import/export. **No Tauri.** Fully testable in the dev container.
- `src-tauri/`: thin Tauri shell. Commands (input validation and DTOs), the watcher wiring and app
  setup. Compiled only on the macOS CI runner, because the dev container has no Linux desktop
  libraries (ADR-0007).
- `src/`: React UI. Talks to Rust only through typed `invoke` wrappers in `src/services/`.

Dependency direction: `src` → (IPC) → `src-tauri` → `knowledge-link-app` → `knowledge-link-core`.
Never the reverse. (ADR-0001 is updated when the workspace is scaffolded.)

## Non-negotiable safety rules (project)

- Filesystem mutation happens only in the core crate, through validated functions. Never from the frontend.
- No Tauri `fs` or `shell` plugin. Capabilities stay minimal (see ADR-0004).
- Never delete recursively. Never delete a source. Removal unlinks only a verified, managed symlink.
- Never overwrite an existing file, directory or unmanaged symlink at a destination.
- Never build shell commands from paths. Prefer `std::fs` and `std::os::unix` APIs.
- Destination checks walk path components with `symlink_metadata` (lstat). No string-prefix-only checks.
- Do not repair a link to an inferred source silently. Repair always needs explicit user approval.
- Tests that touch the filesystem use `tempfile` directories only. Never real user paths.
- Do not store file contents, secrets or environment data in the database, logs or exports.

## Development environment (ADR-0007)

- **Everything runs inside the Docker dev container. Never install toolchains, CLIs or packages on
  the host Mac.** Run `cargo` and `pnpm` only through `docker compose`.
- `node_modules`, the Cargo `target/` and caches live in named Docker volumes, not in the repo.
- macOS `.app` builds and macOS test runs happen on GitHub Actions. The host only runs `git`,
  Docker and the downloaded app.
- The repository is **public**. Never commit personal paths, emails, machine details or real vault
  content in docs, fixtures or tests.

## Commands

Not yet available (Stage B scaffolding pending). Planned form (update when they exist):

- Build image (needs approval; downloads packages): `docker compose build dev`
- Shell: `docker compose run --rm dev`
- Rust tests: `docker compose run --rm dev cargo test --workspace`
- Frontend tests: `docker compose run --rm dev pnpm test`
- Lint/format: `pnpm lint`, `cargo fmt --check`, `cargo clippy --workspace -- -D warnings` (in the container)
- UI in the browser (mocked backend): `docker compose --profile ui up ui` → http://127.0.0.1:5173
- Teardown: `docker compose down --volumes --rmi local` (deletes the containers, volumes and built image; the source is unaffected)
- Dev image policy: zero known vulnerabilities (Docker Scout) before use; pins are in `docker/dev/Dockerfile`.

## Conventions

- Timestamps: UTC, stored as ISO-8601 text produced by SQLite (`strftime('%Y-%m-%dT%H:%M:%fZ','now')`).
- Errors: typed `thiserror` enums in the core crate; mapped to a serializable `AppError { code, message, recovery }` at the command boundary.
- Every new dependency is vetted first (`/vet-package`) and recorded in `docs/development/dependencies.md`.
- After every milestone, update `progress.md`, `current-context.md` and `next-actions.md`.
