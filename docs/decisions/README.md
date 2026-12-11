# Architecture decision records

Format: context, decision, consequences. Status: Proposed, Accepted or Superseded.
An accepted ADR may be amended in place with a dated note (for example a clarified detail or a
refined design). Reversing or replacing a decision needs a new ADR that supersedes it.

| ADR | Title | Status |
|---|---|---|
| 0001 | Reusable core crate in a Cargo workspace (core, app, Tauri shell) | Accepted |
| 0002 | SQLite via rusqlite with hand-rolled `user_version` migrations | Accepted |
| 0003 | Symlink safety model and ownership verification | Accepted |
| 0004 | Minimal Tauri capabilities; no fs/shell plugins; dialogs from Rust | Accepted |
| 0005 | Operation journal and reconciliation for DB/FS consistency | Accepted |
| 0006 | Sensitive-path policy and bounded discovery | Accepted |
| 0007 | Containerized development; macOS builds on GitHub Actions | Accepted |
