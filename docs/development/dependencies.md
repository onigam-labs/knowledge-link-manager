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
| `nodejs-26` | 26.15.0-r0 | Node.js runtime for Vite, React and tests | **Approved by the user 2026-12-11.** Vetting record below. |
| `corepack` | 0.37.0-r0 | Installs the pinned pnpm (Node.js project tool) | **Approved by the user 2026-12-07** (verdict: use with caution). Full vetting record below. |

Installed through corepack (not a Wolfi package):

| Tool | Version | Pin | Status |
|---|---|---|---|
| `pnpm` | 11.29.1 | sha512 `c13adfdb…836c73` (npm registry integrity; full value in the Dockerfile) | **Approved by the user 2026-12-11** (verdict: use with caution); replaces 11.29.0. **Not to be built before 2026-12-17** (7-day minimum release age). Vetting record below. |

### Vetting record: `nodejs-26` 26.15.0-r0 (Wolfi), checked 2026-12-11

Verdict: **Recommended.** Approved by the user on 2026-12-11.

| Check | Result |
|---|---|
| Upstream | Node.js v26.15.0 'Lithium' (LTS), security release of 2026-12-09 (nodejs.org release index; GitHub release notes). Fixes 17 CVEs: 4 High, 12 Medium, 1 Low, mainly in TLS, HTTP/2 and crypto. |
| Wolfi package | `nodejs-26` 26.15.0-r0, published 2026-12-09 for aarch64 and x86_64 (packages.wolfi.dev APKINDEX) |
| Known vulnerabilities | None found in OSV (Wolfi ecosystem) for 26.15.0-r0. For comparison, 26.14.0-r0 has 34 Wolfi advisories. |
| Re-checks in the same session | corepack 0.37.0-r0 (Wolfi) and 0.37.0 (npm): none found |
| Still to do (B2) | Re-scan the base image digest, then build and scan the image with Docker Scout (must report 0) |

### Vetting record: `pnpm` 11.29.1, checked 2026-12-11

Verdict: **Use with caution** (same reasons as 11.29.0 below). Approved by the user on 2026-12-11.

| Check | Result |
|---|---|
| Why the change | pnpm's 11.29.1 release notes (2026-12-10) say it updates vulnerable bundled libraries (`cross-spawn`, `tar`, `glob`, `minimatch`), reads package tarballs the way npm does, and fixes two hardening issues. OSV showed 0 advisories for 11.29.0 because it cannot see bundled code (accepted limitation 4). 11.29.0 is therefore not used. |
| Known vulnerabilities (11.29.1) | None found in OSV |
| Publishing | npm `latest-11` tag; signed provenance attestation; no install scripts; no declared dependencies |
| Pin | `sha512` from the npm registry's integrity value, converted to hex (the same conversion reproduces the previous 11.29.0 pin exactly) |
| Release age | Published 2026-12-10T19:51Z. Decision: apply the 7-day minimum release age, so **no build before 2026-12-17**. |
| pnpm issues checked | #18184 (audit missed advisories with string IDs): fixed in 11.28.13. #18246 (outdated js-yaml fork): fixed in 11.29.0. **#18509 (lock-directory TOCTOU): fixed only in pnpm 12.25.0, not in 11.x.** |
| Accepted limitation (user, 2026-12-11) | #18509 needs attacker code already running inside the container. pnpm 12 stays rejected (native binaries). Revisit if the fix is backported to 11.x. |

### Vetting record: `corepack` 0.37.0 (Wolfi `0.37.0-r0`), checked 2026-12-07

Verdict: **Use with caution.** Approved by the user on 2026-12-07, subject to the conditions below.

| Check | Result |
|---|---|
| Method | Manual checklist ("Vetting process" below; mirrors the maintainer's private dependency rules), 2026-12-07 |
| Artifacts | **Installed:** Wolfi package `corepack` 0.37.0-r0, which Wolfi builds itself from the upstream source. **Checked upstream:** npm release `corepack` 0.37.0 and repository `nodejs/corepack` (official Node.js project, which links back). Rows below say which artifact they describe. |
| Known vulnerabilities (upstream 0.37.0) | None found in OSV or the GitHub Advisory Database (all versions checked) |
| Bundled libraries | All 355 packages in the upstream `yarn.lock` at `v0.37.0` were checked against OSV. The only hit, `tar` 7.5.24 (20 advisories), comes in through `node-gyp`, a development tool. Corepack itself depends on `tar` 8.1.3, which is fixed for all 20. Whether 7.5.24 reaches the bundle **Wolfi builds**: likely not, **not proven**. Check in B2 by finding the bundled `tar` version in the installed corepack. |
| Wolfi package | Built from upstream tag `v0.37.0` with a pinned commit. No Wolfi advisories file exists for corepack. |
| Runtime dependency | Depends on a generic `nodejs`. `nodejs-26` provides `nodejs=<its version>` and is installed in the same `apk add`, so no second Node runtime is expected. **Confirm at build.** |
| Maintenance | Releases every 1–4 months; 0.37.0 published 2026-12-05; repository active, not archived; 144 open issues |
| Reputation | ~11.5M downloads per week; ~3.9k stars; OpenSSF Scorecard **5.2/10** |
| Publishing | Upstream: 1 npm maintainer account; npm releases are signed with provenance attestations. **These cover the npm release only.** The installed Wolfi package is signed with Wolfi's own key. |
| Issues of concern | nodejs/corepack#884 (signature checks with a custom registry). Not applicable: the default npm registry is used. |
| Install scripts / size | None; ~0.5 MB; no runtime npm dependencies |
| License | MIT |
| Need | Installs pnpm pinned to an exact sha512, because Wolfi's own pnpm package is outdated and vulnerable |

### Vetting record: `pnpm` 11.29.0, checked 2026-12-07 (superseded by 11.29.1)

Verdict: **Use with caution.** Approved by the user on 2026-12-07, subject to the conditions below.
**Superseded on 2026-12-11:** 11.29.0 bundles vulnerable libraries (see the 11.29.1 record).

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
| Issues of concern | Closed recently, fix status in 11.x **unknown** at the time (resolved in the 11.29.1 record): pnpm/pnpm#18246 (the lockfile reader uses a js-yaml fork without recent fixes), #18509 (lock-directory TOCTOU), #18184 (`pnpm audit` could silently report no vulnerabilities for some advisory IDs) |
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
     non-root user (UID 65532) from `/tmp`, fails unless `pnpm --version` prints `11.29.1`.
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

Vetted 2026-12-07 and **approved by the user 2026-12-07** (B3). Nothing is installed until B4,
and B4 starts with the lockfile gate below. Versions are the minimum to pin; a newer version needs
a re-check.

| Crate | Version | Purpose | Used by | Licence | Known vulnerabilities (this version) | Status |
|---|---|---|---|---|---|---|
| thiserror | 2.0.21 | Typed errors | core, app, src-tauri | MIT OR Apache-2.0 | none found | Approved |
| rusqlite (`bundled`) | 0.43.0 | SQLite | app | MIT | none found (18 older advisories affect old versions only) | Approved (ADR-0002) |
| ↳ libsqlite3-sys | 0.40.0 | Bundled SQLite **3.54.1** | via rusqlite | MIT | none found (RUSTSEC-2026-0459 fixed in 0.39.0) | Approved |
| rustix | ≥ 1.1.6 | `*at` syscall hardening; also used by tempfile | core | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | none found; **< 1.1.6 is affected by RUSTSEC-2026-0486** | Approved (ADR-0003, hardening before release) |
| tauri / tauri-build | 2.13.0 / 2.8.0 | App framework | src-tauri | Apache-2.0 OR MIT | none found (9 older advisories affect old versions only) | Approved, with caution: large transitive tree, checked by the lockfile gate |
| tauri-plugin-dialog | 2.9.0 | Native pickers, called from Rust | src-tauri | Apache-2.0 OR MIT | none found, none ever | Approved, with caution: depends on tauri-plugin-fs 2.8.0 (see below) |
| tauri-plugin-opener | 2.7.3 | `reveal_item_in_dir` only; **the plugin is never registered** | src-tauri | Apache-2.0 OR MIT | none found, none ever | Approved (ADR-0004) |
| tempfile | 3.27.0 | Test fixtures | dev-dependency | MIT OR Apache-2.0 | none found, none ever | Approved |
| serde | 1.0.229 | IPC DTOs, export/import | app, src-tauri (core: optional feature) | MIT OR Apache-2.0 | none found, none ever | Approved |
| serde_json | ≥ 1.0.157 | JSON for export and IPC | app, src-tauri | MIT OR Apache-2.0 | none found; **1.0.131–1.0.156 are affected by RUSTSEC-2026-0649** (1.0.157 released 2026-12-07) | Approved |
| notify, notify-debouncer-full | — | FS events (FSEvents on macOS) | src-tauri | — | — | **Not vetted yet** (Stage E) |

**Method:** "Vetting process" checklist below. Sources: crates.io API (metadata, licence,
dependencies), OSV API (advisories for every version and for the exact version), deps.dev
(resolved graphs where available), and the published crate source of tauri-plugin-dialog,
tauri-plugin-opener and libsqlite3-sys, read without building or running it. Every repository links
back to its crate; no look-alike names were found.

**Findings and decisions (user, 2026-12-07):**
- **tauri-plugin-dialog depends on tauri-plugin-fs.** The dialog plugin only adds picked paths to
  the fs scope *if* fs is registered (`try_fs_scope`); it never registers fs itself. Decision: use
  the dialog plugin; fs is compiled in but never registered and gets no `fs:` permission
  (ADR-0004). `rfd` 0.18.0 used directly was the alternative.
- **tauri-plugin-opener:** call the exported `reveal_item_in_dir` function, which uses `NSWorkspace`
  on macOS (no shell command). The plugin is not registered, so the WebView has no opener commands
  (its default permissions would allow opening `https://` URLs).
- **Build scripts:** libsqlite3-sys compiles SQLite's C source; tauri-build generates code. Both run
  only in the container.

**Lockfile gate (B4, before the first build):** tauri's transitive tree (several hundred crates)
cannot be checked before a `Cargo.lock` exists. In B4: generate the lockfile in the container
(metadata only, no build scripts run), check every entry against OSV, and show the user the result.
No `cargo build` until it is clean. A crate that fails is reported with an unaffected version or an
alternative.

**Could not check:** tauri's full tree (see the gate); SQLite 3.54.1 against NVD directly (RustSec's
libsqlite3-sys advisories were used); OpenSSF Scorecards; maintainer counts.

Deliberately avoided: chrono/time (SQLite produces timestamps), uuid (INTEGER PKs), migration
libraries, a direct tokio dependency (Tauri provides the runtime) and logging frameworks (the
activity log lives in the DB).

## Frontend packages

Vetted 2026-12-07 and **approved by the user 2026-12-07** (B3). Nothing is installed until B4, and
B4 starts with the lockfile gate below. Exact versions are pinned; a newer version needs a re-check.
"Provenance" means the npm package carries a signed build attestation from the project's CI.

| Package | Version | Purpose | Licence | Provenance | Known vulnerabilities (this version) | Status |
|---|---|---|---|---|---|---|
| react, react-dom | 19.3.1 | UI | MIT | yes | none found (older ones fixed) | Approved |
| @types/react, @types/react-dom | 19.3.3, 19.3.0 | TypeScript types | MIT | no | none found | Approved |
| typescript | 6.0.3 | Type checking | Apache-2.0 | no | none found | Approved. **Not 7.x**: typescript-eslint 8.74.0 requires `<6.1.0` |
| vite | 8.4.1 | Dev server, build | MIT | yes | none found (30 older advisories, fixed) | Approved, with caution: native binaries (rolldown, lightningcss) |
| @vitejs/plugin-react | 6.3.1 | React for Vite | MIT | yes | none found, none ever | Approved |
| tailwindcss, @tailwindcss/vite | 4.3.5 | Styling | MIT | yes | none found, none ever | Approved, with caution: native binary (oxide) |
| @tauri-apps/api | 2.13.0 | IPC bindings | Apache-2.0 OR MIT | yes | none found, none ever | Approved |
| @tauri-apps/cli | 2.13.0 | `tauri build` (macOS CI) | Apache-2.0 OR MIT | yes | none found (1 older, fixed) | Approved, with caution: native binary |
| lucide-react | 1.88.0 | Icons | ISC | yes | none found, none ever | Approved (single maintainer) |
| clsx, tailwind-merge, class-variance-authority | 2.1.1, 3.7.3, 0.7.1 | Class helpers | MIT, MIT, Apache-2.0 | mixed | none found, none ever | Approved |
| vitest | 5.1.2 | Test runner | MIT | yes | none found (3 older, fixed) | Approved |
| jsdom | 31.0.1 | DOM for tests | MIT | yes | none found, none ever | Approved |
| @testing-library/react, /dom, /user-event, /jest-dom | 16.3.3, 10.4.2, 14.6.14, 8.0.0 | UI tests | MIT | yes | none found, none ever | Approved |
| eslint, typescript-eslint | 10.16.0, 8.74.0 | Linting | MIT | no / yes | none found, none ever | Approved |
| eslint-plugin-react-hooks | 7.1.1 | React rules | MIT | no | none found, none ever | Approved |
| prettier | 3.10.2 | Formatting | MIT | no | none found, none ever | Approved |

None of these packages has an install script. Every repository matches its package; React's
moved from `facebook/react` to `react/react` (GitHub redirects; same official organisation).

**Decisions (user, 2026-12-07):**
- **TypeScript 6.0.3**, not 7.0.2 (incompatible with typescript-eslint; native binaries without
  provenance). Revisit when typescript-eslint supports 7.
- **No `eslint-plugin-jsx-a11y` for now:** 6.10.2 does not support ESLint 10. Accessibility is
  covered by UI tests that query by role and accessible name, and by the UX and web-design reviews.
  Re-add the plugin when it supports ESLint 10.
- **Removed** `@tauri-apps/plugin-dialog` (dialogs open from Rust, ADR-0004). **Added**
  `@testing-library/dom`, `@types/react`, `@types/react-dom` (required peers).
- **Deferred to Stage D:** shadcn/ui components and the Radix primitives they need. Components are
  copied in as source by hand (no `npx shadcn`, which downloads and runs code); each Radix package is
  vetted when a component needs it.

**B4 safeguards (approved):**
- **Lockfile gate:** generate `pnpm-lock.yaml` without installing and with scripts blocked, check
  every entry against OSV and run `pnpm audit` (network), show the user the result, and only then run
  `pnpm install`.
- **Minimum release age of 7 days** for npm packages, using pnpm's setting for it (confirm the exact
  name in the pnpm 11.29.1 docs before use). Several approved versions were 2–5 days old when vetted.
- **Accepted limitation:** native binaries (rolldown, lightningcss, Tailwind oxide, the Tauri CLI)
  cannot be inspected by scanners. Most carry provenance; lightningcss does not.

**Method:** "Vetting process" checklist below. Sources: npm registry API (metadata, licence,
scripts, attestations, peers), npm download counts, OSV API (exact versions), deps.dev, GitHub API
(repository identity). **Could not check:** the full trees of vite, vitest, jsdom, eslint and
jest-dom (deps.dev had not resolved these versions; covered by the lockfile gate); OpenSSF
Scorecards.

## CI (GitHub Actions)

| Item | Purpose |
|---|---|
| `actions/checkout`, `actions/setup-node`, `actions/cache`, `actions/upload-artifact` | Official GitHub actions, pinned by SHA |
| pnpm on CI | Use corepack on the runner with the same pinned `pnpm@11.29.1+sha512…` (no third-party action) |
| Rust toolchain | Preinstalled `rustup` on GitHub-hosted runners; pin via `rust-toolchain.toml` |
| Dependabot alerts | Advisory alerts for `Cargo.lock` and `pnpm-lock.yaml`. Enabled on the repository (GitHub setting, nothing installed). Does not cover tools inside the dev image. |
| `pnpm audit` | Planned (B8): a failing step in CI. Not the only advisory source (see pnpm/pnpm#18184). |

Workflow permissions: `contents: read`. No secrets (unsigned builds).
