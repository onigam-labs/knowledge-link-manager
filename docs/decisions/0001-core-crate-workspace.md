# ADR-0001: Reusable core crate in a Cargo workspace

Status: Accepted (2026-12-07), revised before acceptance for the containerized setup (ADR-0007).

## Context
The link engine must be reusable from a future CLI, KUTA, or other apps, and must be testable without a GUI.
The Tauri shell (`src-tauri`) needs Linux desktop libraries to compile, which the dev container
does not have (ADR-0007). Application logic must therefore live outside it to stay testable in the
container.

## Decision
A root Cargo workspace with three members:

| Crate | Responsibility | Depends on | Tested |
|---|---|---|---|
| `crates/knowledge-link-core` | The engine: path validation, symlink create/remove/repair, health classification, discovery. Plain Rust types. | `std`, `thiserror`; `rustix` only if approved (ADR-0003) | In the container, and on macOS CI |
| `crates/knowledge-link-app` | Application services (workflows), SQLite persistence, reconciliation, import/export | `knowledge-link-core`, `rusqlite` (ADR-0002) | In the container, and on macOS CI |
| `src-tauri` | Thin shell: Tauri commands (input validation, DTOs), watcher wiring, app setup | `knowledge-link-app`, Tauri | Compiled on macOS CI only |

Dependency direction: UI (`src/`) → IPC → `src-tauri` → `knowledge-link-app` → `knowledge-link-core`.
Never the reverse.

- Neither `knowledge-link-core` nor `knowledge-link-app` depends on Tauri.
- `knowledge-link-core` has no SQLite or async-runtime dependency. Serde derives sit behind an
  optional `serde` feature.
- Filesystem mutation happens only in `knowledge-link-core`.

## Consequences
- The engine and the services can be tested on their own (`cargo test -p knowledge-link-core`,
  `cargo test -p knowledge-link-app`) in the dev container. `src-tauri` stays small, because it can
  only be compiled and tested on the macOS CI runner.
- DTOs are mapped once at the command boundary, which adds a little boilerplate.
- Dependency rules are enforced by the crate structure and by review: the core must not acquire
  Tauri, SQLite or async-runtime dependencies, and the app crate must not acquire Tauri.
