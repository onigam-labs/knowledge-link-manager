# Progress

Last updated: 2026-12-07. Update after every milestone. Record real test output only.

## Stage A — Planning ✅ (ADRs 0001–0006 accepted 2026-12-07)

- [x] Inspect workspace (empty repo, no commits)
- [x] Identify engineering profiles (global `~/.claude/rules`, review agents, `/vet-package`, `/full-review`)
- [x] Review tool versions. Rust is not on the host, and this is intentional (ADR-0007).
- [x] Architecture plan → `docs/architecture/system-overview.md`
- [x] Threat model → `docs/security/threat-model.md`
- [x] ADRs 0001–0007 → `docs/decisions/`
- [x] Acceptance criteria → `docs/testing/acceptance-criteria.md`
- [x] Dependency plan → `docs/development/dependencies.md`
- [ ] User decisions on open questions

## Prioritized implementation checklist

Order: environment → safety-critical core → persistence → UI → integration → verification.

### Stage B — Foundation
- [x] B1 Base image vetted: 6 candidates rejected, Wolfi `rust:latest-dev` selected (0 known vulnerabilities). `docker/dev/Dockerfile` + `compose.yml` written and reviewed (2026-12-07)
- [x] B1a Patched Node 26 vetted and approved: `nodejs-26` 26.15.0-r0 (2026-12-11); pnpm moved to 11.29.1 (11.29.0 bundles vulnerable libraries)
- [x] B1b Tool vetting: Wolfi pnpm 10.33.1 rejected (18 advisories) → pnpm 11.29.0 via corepack (0); cargo-audit rejected (5 vulns in bundled libraries) → Dependabot alerts (enabled by the user)
- [ ] B2 Not before 2026-12-17 (pnpm 11.29.1 release age). Before building: OSV re-check of nodejs-26, corepack and pnpm; base image re-scan. Build the dev container (needs approval); scan the built image (must be 0); record tool versions from inside it. Approval checks (dependencies.md): Dockerfile checks pass (one Node.js at the pinned version; pnpm as non-root; a different pnpm version fails); a wrong-sha512 throwaway build fails; record the bundled `tar` version in the installed corepack
- [ ] B3 Vet + approve the dependency set: Rust crates and frontend packages approved 2026-12-07; notify (Stage E) and Radix (Stage D) pending
- [ ] B4 Scaffold Tauri 2 + React + TS + Vite (pnpm) in the container; workspace `Cargo.toml`; core crate skeleton; read-only mount design (ADR-0007 Option B, approved 2026-12-11) implemented and verified first, then re-assess threat-model T16
- [ ] B5 Tailwind + shadcn/ui base, light/dark tokens
- [ ] B6 Capabilities + CSP per ADR-0004
- [ ] B7 SQLite init, `0001_init.sql` migration, PRAGMAs, pre-migration backup
- [ ] B8 Lint/format/test configs; `ci.yml` (Linux) + `macos.yml` (tests + manual `.app` build); scheduled weekly OSV check of the pinned corepack and pnpm; blocking advisory checks (OSV on `Cargo.lock`, `pnpm audit`); formatters scoped to `src/`, `crates/`, `src-tauri/`
- [ ] B9 Root docs: README, LICENSE-MIT/LICENSE-APACHE, SECURITY and AGENTS added (2026-12-07); CONTRIBUTING, ROADMAP, CHANGELOG still open
- [ ] B10 First macOS CI build of the empty app shell; download and launch it (verifies the pipeline early)

### Stage C — Core (tests first)
- [ ] C1 Errors module (`CoreError`)
- [ ] C2 Path validation: source, destination (component walk), circularity, sensitive-path policy
- [ ] C3 Create file/dir symlink
- [ ] C4 Ownership check + safe removal
- [ ] C5 Health classification (8 statuses)
- [ ] C6 Repair via temp link + rename
- [ ] C7 Discovery (standard locations + bounded scan + classification)
- [ ] C8 All 18 mandatory backend tests green in the container **and** on the macOS CI runner

### Stage D — UI (browser + mocked backend in the container)
- [ ] D1 App shell + sidebar + theme
- [ ] D2 Onboarding + vault registration
- [ ] D3 Dashboard (real data, all states)
- [ ] D4 Project registration + discovery preview + approval
- [ ] D5 Connections list/details/repair/remove
- [ ] D6 Claude Configuration screen
- [ ] D7 Activity + Settings

### Stage E — Integration
- [ ] E1 Commands + services wired end-to-end
- [ ] E2 Operation journal + startup reconciliation
- [ ] E3 Watcher (debounced) + periodic sweep
- [ ] E4 Export/import with preview

### Stage F — Verification
- [ ] F1 Full test, lint and audit run (container + CI)
- [ ] F2 `/full-review` specialist reviews
- [ ] F3 Manual Obsidian acceptance tests with the CI-built `.app`
- [ ] F4 Known limitations, user guide, release docs
