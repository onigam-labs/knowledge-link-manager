# Progress

Last updated: 2026-12-07. Update after every milestone. Record real test output only.

## Stage A — Planning ✅ (awaiting user decisions; see `next-actions.md`)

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
- [ ] B1 Vet the `rust` and `node` base images; write `Dockerfile` + `compose.yml` (non-root, named volumes, localhost-only port)
- [ ] B2 Build the dev container; record tool versions from inside it
- [ ] B3 Vet + approve the dependency set
- [ ] B4 Scaffold Tauri 2 + React + TS + Vite (pnpm) in the container; workspace `Cargo.toml`; core crate skeleton
- [ ] B5 Tailwind + shadcn/ui base, light/dark tokens
- [ ] B6 Capabilities + CSP per ADR-0004
- [ ] B7 SQLite init, `0001_init.sql` migration, PRAGMAs, pre-migration backup
- [ ] B8 Lint/format/test configs; `ci.yml` (Linux) + `macos.yml` (tests + manual `.app` build)
- [ ] B9 Root docs: README (Docker-only setup), LICENSE, SECURITY, CONTRIBUTING, ROADMAP, CHANGELOG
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
