# Current context

Last updated: 2026-12-07

- **Stage:** A (Planning) finished. Stage B starts once the open decisions in `next-actions.md` are made.
- **Repo:** branch `main`, one local commit (planning docs). Remote `origin` is the public repo
  `onigamaru/knowledge-link-manager`; nothing has been pushed. License: `MIT OR Apache-2.0`.
- **Bundle identifier:** `io.github.onigamaru.knowledge-link-manager`.
- **Dev environment:** all tooling lives in a Docker dev container (ADR-0007). Nothing is installed
  on the host Mac. macOS builds and macOS test runs happen on GitHub Actions.
- **Host:** macOS on Apple Silicon with Docker, git and Homebrew present. Host Node/pnpm are not
  used for this project.
- **Key design choices:** Tauri-free core crate (ADR-0001); rusqlite + `user_version` migrations
  (ADR-0002); ownership = registry row + exact `read_link` match, create via `symlink` EEXIST,
  repair via temp link + `rename` (ADR-0003); no fs/shell plugins (ADR-0004); operation journal +
  reconciliation, never auto-fix (ADR-0005); deny-list + bounded discovery (ADR-0006).
- **Where to look:** architecture `docs/architecture/system-overview.md`; risks
  `docs/security/threat-model.md`; checklist `docs/development/progress.md`.
