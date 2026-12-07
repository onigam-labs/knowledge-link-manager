# Next actions

Last updated: 2026-12-07

## Decided (2026-12-07)

- License: `MIT OR Apache-2.0` (dual). Add `LICENSE-MIT` and `LICENSE-APACHE` in Stage B9.
- `rustix`: std-only first; add rustix hardening (vetted) after the core works (ADR-0003).
- Bundle identifier: `io.github.onigamaru.knowledge-link-manager`
  (app data: `~/Library/Application Support/io.github.onigamaru.knowledge-link-manager/`).
- Repository: public `onigamaru/knowledge-link-manager`, **SHA-256 object format** (local and remote).
  Committer name `onigamaru` (repo-local git config). Planning docs and `.gitignore` are pushed to `main`.

## Open

1. **ADRs 0001–0006:** the user is reviewing them; wait for feedback before marking them Accepted.
2. **SHA-256 compatibility:** confirm in Stage B that `actions/checkout`, the other CI actions and
   the Git in the dev container work with a SHA-256 repository. If they don't, raise it with the
   user before working around it.

## Then (Stage B)

1. After ~2026-12-09: find the patched `nodejs-26` in the Wolfi index, update `NODEJS_VERSION`
   in `docker/dev/Dockerfile`, and re-scan the base image digest (refresh it if needed).
2. Vet `pnpm` 10.33.1 and `cargo-audit` 0.23.0 (Wolfi) and report.
3. With user approval: `docker compose build dev`, then scan the built image with Docker Scout
   (must report 0). Record the tool versions.
4. Vet the Rust and npm dependency set and report; scaffold after approval. The workspace gets a
   Tauri-free `knowledge-link-app` crate (update ADR-0001).
