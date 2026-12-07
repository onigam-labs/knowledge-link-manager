# ADR-0001: Reusable core crate in a Cargo workspace

Status: Proposed (2026-12-07)

## Context
The link engine must be reusable from a future CLI, KUTA, or other apps, and must be testable without a GUI.

## Decision
A root Cargo workspace with members `src-tauri` and `crates/knowledge-link-core`. The core crate
depends only on `std`, `thiserror` and, if approved, `rustix` (ADR-0003). It exposes plain Rust types.
Serde derives sit behind an optional `serde` feature, so that callers who need serialization can enable it.
The Tauri crate owns DTOs, persistence and IPC.

## Consequences
- The core crate can be tested on its own with `cargo test -p knowledge-link-core`.
- DTOs are mapped once at the command boundary, which adds a little boilerplate.
- The core must not acquire Tauri, SQLite or async-runtime dependencies. Reviews enforce this.
