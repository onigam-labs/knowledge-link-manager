# Current context

Last updated: 2026-12-11

- **Stage:** B (Foundation). The dev container is designed (`docker/dev/Dockerfile`, `compose.yml`)
  but **not built**. Node pinned to `nodejs-26` 26.15.0-r0 (approved 2026-12-11). pnpm 11.29.1
  comes via corepack; the build waits until 2026-12-17 (7-day minimum release age); cargo-audit was rejected (Dependabot alerts are used instead).
- **Repo:** public `onigamaru/knowledge-link-manager`, branch `main`, SHA-256 object format.
  Pushed to GitHub; check `git status -sb` for unpushed or uncommitted work. License: `MIT OR Apache-2.0`.
- **Bundle identifier:** `io.github.onigamaru.knowledge-link-manager`.
- **Dev environment:** all tooling lives in a Docker dev container on Chainguard Wolfi, which must scan
  with zero known vulnerabilities (ADR-0007). Nothing is installed
  on the host Mac. macOS builds and macOS test runs happen on GitHub Actions.
- **Host:** macOS with Docker and git; no project toolchains on the host.
- **Root docs:** `README.md`, `SECURITY.md` (GitHub private vulnerability reporting),
  `AGENTS.md` (rules for non-Claude agents), `LICENSE-MIT`, `LICENSE-APACHE`.
- **Key design choices:** Tauri-free core crate (ADR-0001); rusqlite + `user_version` migrations
  (ADR-0002); ownership = registry row + exact `read_link` match, create via `symlink` EEXIST,
  repair via temp link + `rename` (ADR-0003); no fs/shell plugins (ADR-0004); operation journal +
  reconciliation, never auto-fix (ADR-0005); deny-list + bounded discovery (ADR-0006). ADRs 0001–0006
  accepted (2026-12-07): three crates, dialogs from Rust, strict CSP, cloud-sync warning.
- **Where to look:** architecture `docs/architecture/system-overview.md`; risks
  `docs/security/threat-model.md`; checklist `docs/development/progress.md`.
