# Next actions

Last updated: 2026-12-11

## Decided (2026-12-07)

- License: `MIT OR Apache-2.0` (dual). `LICENSE-MIT` and `LICENSE-APACHE` added (2026-12-07).
- ADRs 0001–0006 accepted by the user (2026-12-07), some with changes recorded in each ADR.
- `rustix`: std-only first; vet in B3 and add the hardening before release if it passes (ADR-0003).
- Bundle identifier: `io.github.onigamaru.knowledge-link-manager`
  (app data: `~/Library/Application Support/io.github.onigamaru.knowledge-link-manager/`).
- Repository: public `onigamaru/knowledge-link-manager`, **SHA-256 object format** (local and remote).
  Committer name `onigamaru` (repo-local git config). Push state: see `current-context.md`.

## Open

1. **SHA-256 compatibility:** confirm in Stage B that `actions/checkout`, the other CI actions and
   the Git in the dev container work with a SHA-256 repository. If they don't, raise it with the
   user before working around it.

## Then (Stage B)

1. Done 2026-12-11: `nodejs-26` 26.15.0-r0 vetted and approved; pin set. pnpm moved to 11.29.1
   (11.29.0 bundles vulnerable libraries); #18509 accepted as a limitation (`dependencies.md`).
2. **On or after 2026-12-17** (pnpm 11.29.1's 7-day minimum release age), before building:
   - re-run OSV for nodejs-26, corepack and pnpm, and check for a newer 11.x or Node 26 release
     (approval condition 2);
   - with the user's approval, re-scan the base image digest with Docker Scout (refresh it if
     needed).
3. With user approval: build (`docker compose -f compose.yml --env-file /dev/null build dev`), then
   scan the built image with Docker Scout (must report 0). Record the tool versions.
   Approval checks from `dependencies.md`:
   - the Dockerfile checks pass (exactly one Node.js runtime at the pinned version; pnpm works as
     the non-root user; a project asking for a different pnpm version fails);
   - a throwaway build with one character of the sha512 in `PNPM_SPEC` changed fails;
   - the `tar` version bundled in the installed corepack is recorded (expected 8.x).
4. In B8: add a scheduled CI job that re-checks OSV for the pinned corepack and pnpm (condition 2,
   weekly), and blocking advisory checks (OSV on every `Cargo.lock` entry, `pnpm audit`). Scope
   auto-formatters to `src/`, `crates/` and `src-tauri/`; docs are edited on the Mac and are read-only
   in the container.
5. At the start of B4: implement the mount design approved 2026-12-11 (ADR-0007, Option B:
   everyday `dev`/`ui` read-only, a `write` service used only with approval). Show the user the
   `compose.yml` change first, run the four verification checks in ADR-0007, then re-assess
   threat-model T16 (currently High). Until then, start containers from the terminal with the
   safe compose command, not with VS Code's Container Tools "Compose Up" buttons (they run plain
   `docker compose`).
6. Rust crates vetted and approved (2026-12-07, `dependencies.md`). Frontend packages vetted and
   approved (2026-12-07). B4 starts with the lockfile gates (Cargo and pnpm: OSV check of every
   entry, shown to the user, before any `cargo build` or `pnpm install`) and a 7-day minimum
   release age for npm packages. At scaffolding, configure
   pnpm so it does not manage its own version (confirm the setting name in pnpm 11.29.1's docs first). The workspace has three
   crates per ADR-0001 (accepted): `knowledge-link-core`, `knowledge-link-app`, `src-tauri`.
