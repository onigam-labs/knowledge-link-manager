# MVP acceptance criteria

Status: Baseline from the spec (§16), refined into verifiable checks. Last revised: 2026-12-07.
Audience: developers and reviewers.

"Verified by": **A** = automated test (in the dev container, plus the macOS CI job for core tests),
**M** = manual test on macOS with a downloaded CI build (see `manual-test-guide.md`, to be written).
A feature counts as verified only once its automated tests also pass on the macOS CI runner.

| # | Criterion | Verified by | How |
|---|---|---|---|
| AC1 | App launches on macOS (Apple Silicon) | M | Unsigned `.app` from the GitHub Actions build reaches onboarding |
| AC2 | Register an Obsidian vault (existing or new directory); `.obsidian` detection shown | A + M | Service tests on tempdirs; component test of the form |
| AC3 | Register an existing project without moving it | A + M | Service + component tests |
| AC4 | Discovery finds standard sources and bounded Markdown, is read-only, and excludes denied dirs | A | Core discovery tests on fixtures, including limit and symlink-loop fixtures |
| AC5 | User previews and approves each proposed connection; nothing is linked without approval | A + M | Component test: approve a subset → only those are created |
| AC6 | Creates file and directory symlinks inside the vault | A | Core tests |
| AC7 | Linked documents are visible and editable in Obsidian; new files in linked dirs appear | M | Manual guide with a temporary vault |
| AC8 | Broken links are detected; all 8 statuses are reachable | A | Health classification test per status |
| AC9 | Repair a broken link with preview and approval; a failed repair preserves the previous state | A + M | Core + service tests with injected failure |
| AC10 | Safe removal: only managed, in-vault, target-matching symlinks are unlinked | A | Negative tests: regular file, dir, unmanaged link, mismatched target |
| AC11 | Source files are unchanged after removal (content and mtime compared) | A | Core test |
| AC12 | Settings persist across restarts | A + M | DB repository test; manual relaunch |
| AC13 | Health info is accurate after startup, mutation, FS event, periodic sweep and manual check | A + M | Service tests; manual move-source test (real FSEvents) |
| AC14 | All mandatory backend and frontend tests (spec §13) pass; fmt/clippy/eslint are clean | A | Container run and CI run output recorded in `progress.md` |
| AC15 | Docs cover install, usage, limitations and troubleshooting, and match the implementation | Review | technical-documentation review |

## Non-functional

- NF1: Every consequential filesystem operation has a confirmation dialog that names its effect.
- NF2: All screens work keyboard-only. Status is never conveyed by colour alone. Form labels are
  visible. Checked with automated a11y assertions plus a manual VoiceOver pass.
- NF3: No network access at runtime. The CSP blocks remote origins.
- NF4: No file contents in the DB, logs or exports. A test asserts the export schema.
- NF5: The development environment is fully containerized. A fresh clone needs only Docker to run
  every check, and the teardown command in ADR-0007 removes the containers, volumes and dev image;
  the source tree is unaffected.
