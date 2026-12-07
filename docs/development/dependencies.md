# Dependencies

Status: **Proposed. None installed.** Audience: developers. Last revised: 2026-12-07.
Every item is vetted (the "Vetting process" checklist below) and approved before it is added, and versions are pinned
(lockfiles, image digests, action SHAs). Everything below is installed **inside the dev container
or the CI runner only, never on the host Mac** (ADR-0007).

## Host requirements (already present; nothing new to install)

| Tool | Use |
|---|---|
| Docker (Desktop) | Runs the dev container |
| git | Commits and pushes (each push needs approval) |
| A web browser | Viewing the UI during development; downloading CI builds |
| Obsidian | Manual acceptance tests only |

## Container images

Selected after a scan comparison of six candidates. See ADR-0007, "Base image selection".

| Image | Purpose | Pin | Scan (2026-12-07) |
|---|---|---|---|
| `cgr.dev/chainguard/rust:latest-dev` (Wolfi) | Dev image base: rustc, cargo, clippy, rustfmt, gcc, git | `sha256:c44aab4647ba069786809ba744d30ad56bfe480e8e6bff4218dd62d1235af41c` | 0 known vulnerabilities (527 packages) |

Wolfi packages added in `docker/dev/Dockerfile`, all from `packages.wolfi.dev`:

| Package | Version | Purpose | Status |
|---|---|---|---|
| `nodejs-26` | 26.14.0-r0 | Node.js runtime for Vite, React and tests | **Not vetted, not approved.** Also blocked by the Node security release due ~2026-12-09. Before building: pick the patched package, vet it (full checklist, including Wolfi advisories), get the user's approval, then re-scan. |
| `corepack` | 0.37.0-r0 | Installs the pinned pnpm (Node.js project tool) | **Approved by the user 2026-12-07** (verdict: use with caution). Full vetting record below. |

Installed through corepack (not a Wolfi package):

| Tool | Version | Pin | Status |
|---|---|---|---|
| `pnpm` | 11.29.0 | sha512 `d913f9b3…bc8a96` (npm registry integrity; full value in the Dockerfile) | **Approved by the user 2026-12-07** (verdict: use with caution). Full vetting record below. |

### Vetting record: `corepack` 0.37.0 (Wolfi `0.37.0-r0`), checked 2026-12-07

Verdict: **Use with caution.** Approved by the user on 2026-12-07, subject to the conditions below.

| Check | Result |
|---|---|
| Method | Manual checklist ("Vetting process" below; mirrors the maintainer's private dependency rules), 2026-12-07 |
| Artifacts | **Installed:** Wolfi package `corepack` 0.37.0-r0, which Wolfi builds itself from the upstream source. **Checked upstream:** npm release `corepack` 0.37.0 and repository `nodejs/corepack` (official Node.js project, which links back). Rows below say which artifact they describe. |
| Known vulnerabilities (upstream 0.37.0) | None found in OSV or the GitHub Advisory Database (all versions checked) |
| Bundled libraries | All 355 packages in the upstream `yarn.lock` at `v0.37.0` were checked against OSV. The only hit, `tar` 7.5.24 (20 advisories), comes in through `node-gyp`, a development tool. Corepack itself depends on `tar` 8.1.3, which is fixed for all 20. Whether 7.5.24 reaches the bundle **Wolfi builds**: likely not, **not proven**. Check in B2 by finding the bundled `tar` version in the installed corepack. |
| Wolfi package | Built from upstream tag `v0.37.0` with a pinned commit. No Wolfi advisories file exists for corepack. |
| Runtime dependency | Depends on a generic `nodejs`. `nodejs-26` provides `nodejs=26.14.0-r0` and is installed in the same `apk add`, so no second Node runtime is expected. **Confirm at build.** |
| Maintenance | Releases every 1–4 months; 0.37.0 published 2026-12-05; repository active, not archived; 144 open issues |
| Reputation | ~11.5M downloads per week; ~3.9k stars; OpenSSF Scorecard **5.2/10** |
| Publishing | Upstream: 1 npm maintainer account; npm releases are signed with provenance attestations. **These cover the npm release only.** The installed Wolfi package is signed with Wolfi's own key. |
| Issues of concern | nodejs/corepack#884 (signature checks with a custom registry). Not applicable: the default npm registry is used. |
| Install scripts / size | None; ~0.5 MB; no runtime npm dependencies |
| License | MIT |
| Need | Installs pnpm pinned to an exact sha512, because Wolfi's own pnpm package is outdated and vulnerable |

### Vetting record: `pnpm` 11.29.0, checked 2026-12-07

Verdict: **Use with caution.** Approved by the user on 2026-12-07, subject to the conditions below.

| Check | Result |
|---|---|
| Method | Manual checklist ("Vetting process" below; mirrors the maintainer's private dependency rules), 2026-12-07 |
| Source | npm `pnpm` (the installed artifact, fetched by corepack); repository `pnpm/pnpm`, which links back |
| Known vulnerabilities (11.29.0) | None found in OSV or the GitHub Advisory Database |
| Past advisories | 32 in total, **28 published in 2026**, all fixed in current release lines. Expect frequent security updates. |
| Bundled libraries | **Could not be checked.** pnpm ships ~23.6 MB of bundled code with no declared dependencies. Reading the monorepo lockfile at `v11.29.0` was inconclusive. This is an accepted, named limitation. |
| Maintenance | 101 releases of 11.x since 2025-11; 11.29.0 published 2026-11-22; repository active; 11 open issues |
| Reputation | Very high download counts; ~37k stars; OpenSSF Scorecard **7.7/10** |
| Publishing | 2 npm maintainers; signed releases with provenance attestations |
| Issues of concern | Closed recently, fix status in 11.x **unknown**: pnpm/pnpm#18246 (the lockfile reader uses a js-yaml fork without recent fixes), #18509 (lock-directory TOCTOU), #18184 (`pnpm audit` could silently report no vulnerabilities for some advisory IDs) |
| Install scripts / native code | None; plain JavaScript |
| License | MIT |
| Need | The stack's package manager (React, Vite, Tauri CLI) |

### Conditions of approval (corepack and pnpm)

Owner of all conditions: the maintainer.

1. **Build-time checks.**
   - *Automated, in `docker/dev/Dockerfile` (implemented, not yet run):* the smoke test fails
     unless exactly one Node.js runtime package (`nodejs` or `nodejs-NN`) is installed and `node`
     reports the pinned version, and unless a scratch project asking for pnpm 11.28.0 is refused
     with corepack's network-disabled error, with nothing installed. A second step, run as the
     non-root user (UID 65532) from `/tmp`, fails unless `pnpm --version` prints `11.29.0`.
     These checks cover corepack only; pnpm's own version management is configured at B4.
   - *Manual, once in B2 (planned):* a throwaway build with one character of the sha512 in
     `PNPM_SPEC` changed must fail. This test must fail on purpose, so it cannot live in a normal
     build.
2. **Re-check before every image build or pin change, and at least weekly while the image is in
   use:** run OSV for corepack and pnpm, and move promptly to the newest clean 11.x release. Planned
   (B8): a scheduled CI job that runs this OSV check automatically.
3. **Do not rely on `pnpm audit` alone** (see #18184). Dependabot alerts remain the primary source
   for the project's dependencies (`Cargo.lock`, `pnpm-lock.yaml`). **Dependabot does not cover
   the pnpm and corepack tools inside the image.** Condition 2 is the only check for them.
4. **Accepted limitation:** pnpm's bundled code cannot be enumerated or checked by OSV. Accepted
   by the user on 2026-12-07. Revisit when pnpm publishes an SBOM for its bundle, or when a scanner
   can read it.

Rejected (2026-12-07):

| Candidate | Reason |
|---|---|
| Wolfi `pnpm` 10.33.1 | 18 advisories (11 HIGH), fixed only in 10.34.5+/11.11+; Wolfi has no backports |
| `pnpm` 12.26.0 | Native per-platform binaries with an embedded Node runtime (invisible to scanners); install scripts; may not work through corepack |
| `cargo-audit` 0.23.0 | Bundles `libz-sys` 1.1.31, `quinn-proto` 0.11.18, `quinn-udp` 0.5.15 and `url` 2.5.8, which have 5 known vulnerabilities, plus `heapless`/`rustix` unsound notices. No newer release. |

**No Linux desktop libraries** (WebKitGTK/GTK) are installed. `src-tauri` is compiled only on the
macOS CI runner (ADR-0007).

**Policy:** the built image must scan with zero known vulnerabilities before it is used.

## Vetting process (every new tool or package)

Use `/vet-package` where available (maintainer's Claude setup); otherwise run this checklist manually. Record which
method was used.

1. **Identity:** exact name and version, registry page, source repository (links back), look-alike names.
2. **Vulnerabilities:** an OSV/GHSA check of the exact version, including its bundled or locked
   libraries where they can be listed. An image scan alone is not enough, because it only sees
   what package metadata describes.
3. **Maintenance:** release dates and cadence, maintainers, archived or deprecated status, ownership changes.
4. **Reputation:** downloads, stars, OpenSSF Scorecard.
5. **Problems:** recent issues about security, malware, breakage or abandonment.
6. **Footprint:** install scripts, native code, dependencies, what else it pulls in.
7. **License:** SPDX identifier.
8. **Need:** why it is needed; alternatives.
9. **Verdict:** Recommended, Use with caution or Do not use, with reasons.
10. **Approval:** the user's explicit decision and its date. Nothing is installed before this.
11. **Conditions:** each with an owner and a trigger.
12. **Record** the result here, including rejected candidates and why.
13. **Container changes:** a Docker Scout scan of the built image (must report 0).

## Rust crates

| Crate | Purpose | Used by | Notes |
|---|---|---|---|
| tauri (2.x), tauri-build | App framework | src-tauri | Required by the spec |
| tauri-plugin-dialog | Native pickers | src-tauri | ADR-0004 |
| tauri-plugin-opener | Reveal in Finder (Rust-side only) | src-tauri | ADR-0004 |
| serde, serde_json | IPC DTOs, config export/import | src-tauri (core: optional feature) | |
| rusqlite (`bundled`) | SQLite | src-tauri | ADR-0002 |
| thiserror | Typed errors | core, src-tauri | |
| notify, notify-debouncer-full | FS events (FSEvents on macOS) | src-tauri | Verify mutual version compatibility |
| tempfile | Test fixtures | dev-dependency | |
| rustix | `*at` syscall hardening | core | **Optional**, ADR-0003 decision |

Deliberately avoided: chrono/time (SQLite produces timestamps), uuid (INTEGER PKs), migration
libraries, a direct tokio dependency (Tauri provides the runtime) and logging frameworks (the
activity log lives in the DB).

## Frontend packages

| Package | Purpose |
|---|---|
| react, react-dom | UI |
| typescript, vite, @vitejs/plugin-react | Build |
| tailwindcss, @tailwindcss/vite | Styling |
| @tauri-apps/api, @tauri-apps/plugin-dialog, @tauri-apps/cli | Tauri bindings and CLI (project-local devDependency) |
| lucide-react | Icons |
| shadcn/ui components (vendored source) + the Radix primitives they need, class-variance-authority, clsx, tailwind-merge | Accessible components. Generate only the ones used. |
| vitest, jsdom, @testing-library/react, @testing-library/user-event, @testing-library/jest-dom | Tests |
| eslint, typescript-eslint, eslint-plugin-react-hooks, eslint-plugin-jsx-a11y, prettier | Lint/format |

Deliberately avoided for now: a router (six fixed sections use view state), a data-fetching
library and a global state library.

## CI (GitHub Actions)

| Item | Purpose |
|---|---|
| `actions/checkout`, `actions/setup-node`, `actions/cache`, `actions/upload-artifact` | Official GitHub actions, pinned by SHA |
| pnpm on CI | Use corepack on the runner with the same pinned `pnpm@11.29.0+sha512…` (no third-party action) |
| Rust toolchain | Preinstalled `rustup` on GitHub-hosted runners; pin via `rust-toolchain.toml` |
| Dependabot alerts | Advisory alerts for `Cargo.lock` and `pnpm-lock.yaml`. Enabled on the repository (GitHub setting, nothing installed). Does not cover tools inside the dev image. |
| `pnpm audit` | Planned (B8): a failing step in CI. Not the only advisory source (see pnpm/pnpm#18184). |

Workflow permissions: `contents: read`. No secrets (unsigned builds).
