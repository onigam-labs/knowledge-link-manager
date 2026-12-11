# ADR-0007: Containerized development, macOS builds on GitHub Actions

Status: Accepted (2026-12-07). The user decided this. Image versions are chosen at vetting in Stage B.

## Context
The maintainer does not want development toolchains or libraries installed on their Mac. The
whole environment must be easy to destroy and recreate. The product, however, is a **macOS**
desktop app, and a Linux container cannot build or run a macOS `.app`. The project will be a
public open-source repository.

## Decision

### 1. All development happens in one Docker dev container
- **Image:** our own image (`docker/dev/Dockerfile`) built on Chainguard's Wolfi
  `cgr.dev/chainguard/rust:latest-dev`, pinned by digest. Node.js 26 and corepack are added from
  Wolfi's package repository at pinned versions; pnpm 11.29.1 is installed through corepack with a
  sha512 pin. cargo-audit was rejected (see "Base image selection" below).
- **Vulnerability policy:** the image must scan with **zero known vulnerabilities** (Docker
  Scout) before it is used. The build does not run `apk upgrade`; base packages come only from the
  pinned digest, so builds are reproducible and fixes arrive by moving the digest (decided
  2026-12-11). Pins change only after the new version is re-scanned. A scheduled CI OSV check of the image's
  tools is planned (B8); a CI image scan is not yet planned.
- **No Linux desktop libraries** (WebKitGTK/GTK). The `src-tauri` crate is not compiled in the
  container (see "Consequences").
- **User:** Chainguard's non-root user with the fixed UID/GID 65532 (no mapping to the host UID).
  On Docker Desktop for Mac, files the container writes into the repository are expected to appear
  as owned by the host user (to confirm in B2). Linux hosts may see UID 65532.
- **Mounts:** only the repository is bind-mounted, at `/workspace`. There are no home-directory,
  SSH or Docker-socket mounts, and no credentials in the container. The repository's `.git`
  folder is mounted a second time, **read-only**, so code running in the container (npm packages,
  build scripts, pnpm's bundled code) cannot plant git hooks or change git config that git on
  the Mac would later run with the user's privileges. Git commands that write (commit, fetch)
  therefore run on the Mac.
- **Other read-only paths:** files that tools on the Mac read or run are also mounted read-only:
  `compose.yml` and `docker/` (how the next container starts), `CLAUDE.md` and `docs/` (what
  Claude Code reads at session start), and `.claude/` and `.vscode/` (Claude Code hooks and editor
  tasks; created empty on the Mac if missing), and `AGENTS.md` (rules for other AI agents, such
  as Codex). Docs are edited on the Mac.
- **Mount design (decided 2026-12-07; design "Option B" approved by the user 2026-12-11; not yet
  implemented):** the read-only paths above are a deny-list, and reviews showed it cannot cover
  every file that host tools read or run (for example `compose.yaml`, `.mcp.json`,
  `CLAUDE.local.md`, `AGENTS.override.md`, `AGENTS.md`/`CLAUDE.md` in subfolders,
  `*.code-workspace`). It is replaced by **read-only by default, writable on purpose**:

  | Service | Repository access | Used for | When |
  |---|---|---|---|
  | `dev`, `ui` | **Entirely read-only.** Writable only: named volumes for `node_modules`, `target`, the Cargo and pnpm caches, and `dist` (build output), none of which are in the repository folder | tests, lint and format checks, type checks, the UI dev server, installs from the existing lockfile (`pnpm install --frozen-lockfile`, `cargo … --locked`) | everyday |
  | `write` | Writable, except the deny-list above (`.git`, `compose.yml`, `docker/`, `CLAUDE.md`, `AGENTS.md`, `docs/`, `.claude/`, `.vscode/`), which stays read-only | updating lockfiles after an approved dependency change (the lockfile gate), and auto-formatting | rarely; **each run needs the user's approval** and is followed by the session check, where only lockfile or formatting changes are expected |

  Code is written on the Mac (by the developer or an agent's file tools), not from inside the
  container, so everyday work needs no write access to the repository. Generated Tauri files
  (`src-tauri/gen/`) are produced only on the macOS CI runner.

  **Verification at the start of B4, before scaffolding relies on it:** (1) in `dev`, writing
  anywhere under `/workspace`, including `src/`, fails, and the volumes are writable; (2) in
  `write`, sources and lockfiles are writable and the deny-list paths are not; (3)
  `pnpm install --frozen-lockfile` and `cargo test --locked` work with the repository read-only;
  (4) Docker creates the `node_modules/`, `target/` and `dist/` mount points inside the read-only
  bind (fallback if not: create these git-ignored empty folders on the Mac once). Then re-assess
  T16 (expected: High → Medium).
- **Compose invocation:** always `docker compose -f compose.yml --env-file /dev/null …`. Naming the
  file disables the automatic `compose.override.yml` merge, and `--env-file /dev/null` ignores a
  project `.env`. Either file could be planted from inside the container, and `.env` is git-ignored.
- **Residual risk:** container code can still create or change other tracked, untracked and
  git-ignored files, including a nested `.git` folder in a subdirectory that a shell prompt or
  editor might act on. Before starting a container, close this folder in VS Code and quit any AI coding agent working on it (Claude Code, Codex). After the session, before reopening them, run on the
  Mac the four session-check commands listed in `CLAUDE.md` (a git status with
  `GIT_OPTIONAL_LOCKS=0`, plus case-insensitive searches for nested or bare git repositories and for
  agent instruction or config files (`AGENTS*.md`, `CLAUDE*.md`, `.mcp.json`, `.codex/`)). Review anything unexpected before committing or reopening the
  folder. This detects; it does not prevent, and it is the only protection against planted agent
  instructions until the allow-list mounts exist, because agents load their instruction files
  before they can run anything. Recommended host setting:
  `git config --global safe.bareRepository explicit`.
- **Named volumes** hold everything heavy, so none of it lands in the repo folder on the Mac:
  `node_modules`, the Cargo `target/` directory, the Cargo registry/git cache and the pnpm store.
- **Network:** the Vite dev server publishes port 5173 on `127.0.0.1` only. Outbound network is
  intended only for installing dependencies, but it is **not restricted**.
- **Teardown:** `docker compose -f compose.yml --env-file /dev/null down --volumes --rmi all`
  removes the containers, the volumes (caches and `node_modules` only) and the dev image. The
  source code is unaffected. The Chainguard base image and Docker's build cache stay until
  removed separately (`docker builder prune` affects all projects).

### 2. What runs where

| Task | Where |
|---|---|
| `cargo fmt/clippy/test` (core + src-tauri), `pnpm lint/test/typecheck` | Container |
| UI development: Vite dev server viewed in the Mac's browser, with a mocked `invoke` layer | Container |
| Core tests on real macOS (APFS, `/private/var` canonicalization) | GitHub Actions `macos` runner |
| `pnpm tauri build` → unsigned `.app` artifact | GitHub Actions `macos` runner, manual trigger |
| Manual Obsidian acceptance tests | Mac: downloaded `.app` + temporary vault. No dev tools needed. |
| `git` commit/push | Host (git is already installed). Every push needs approval. |

### 3. CI workflows
- `ci.yml` (on push/PR, Linux runner): runs the same checks as the container.
- `macos.yml` (on PR to `main` + manual): core tests on macOS. A manual `workflow_dispatch` input
  builds the `.app` and uploads it as an artifact.
- `permissions: contents: read`. Actions are pinned by commit SHA, and only official
  `actions/*` actions are used where possible. Each third-party action is vetted. No secrets are
  required, because the build is unsigned.

## Base image selection (2026-12-07)

All candidates were scanned read-only with Docker Scout for linux/arm64. Counts are unique CVEs
(Critical / High / Medium / Low).

| Candidate | Result | Verdict |
|---|---|---|
| `rust:1.100.1-slim-trixie` (official) | ~0 / 3 / 1 / 111 (from the Docker Hub page; labels inferred) | Rejected |
| `node:26.14.0-trixie-slim` (official) | ~0 / 23 / 7 / 38 (from the Docker Hub page; labels inferred) | Rejected |
| `rust:1.100.1-alpine3.24` (official) | 1 / 14 / 7 / 0 | Rejected |
| `node:26.14.0-alpine3.24` (official) | 1 / 31 / 8 / 0 | Rejected |
| `dhi.io/rust:1.100.1-debian13-dev` (Docker Hardened) | 10 / 51 / 51 / 10 | Rejected |
| `dhi.io/node:26.14.0-debian13-dev` (Docker Hardened) | 6 / 76 / 55 / 14 | Rejected |
| `cgr.dev/chainguard/wolfi-base` | 0 / 0 / 0 / 0 (73 packages) | Passed |
| `cgr.dev/chainguard/rust:latest-dev` | 0 / 0 / 0 / 0 (527 packages; Rust 1.100.1) | **Selected** |
| `cgr.dev/chainguard/node:latest-dev` | 0 / 0 / 0 / 0 (432 packages; Node 26.14.0) | Passed (not used; Node comes from Wolfi packages) |

Most findings in the rejected images were in system packages marked "not fixed" upstream
(curl, krb5, OpenSSL, util-linux, glibc) and in npm's bundled libraries. The Wolfi scans used the
signed SBOM and provenance attestations published with the images.

**Trade-offs of Wolfi:**
- The free tier publishes only `latest` tags. Digest pinning keeps builds reproducible.
- Wolfi is a rolling distribution. Old package versions may disappear, so pins must be refreshed.
- The registry is `cgr.dev` (Chainguard), not Docker Hub. No login is needed.
- **pnpm (revised 2026-12-07):** Wolfi's own `pnpm` package (10.33.1) has 18 known advisories
  that the image scan did not detect. Decision: install **pnpm 11.x through corepack** (Wolfi
  package), pinned to the npm registry's sha512 fingerprint. It has 0 advisories (OSV), is plain
  JavaScript and has no install scripts. pnpm 12 was rejected: it ships native binaries with an
  embedded Node runtime that scanners cannot see, and relies on install scripts.
- **cargo-audit rejected:** 0.23.0, the latest release, bundles libraries with 5 known
  vulnerabilities (libz-sys, quinn-proto ×2, quinn-udp, url). Dependency advisories come from
  **GitHub Dependabot alerts** (enabled on the repository) and `pnpm audit`.
- **Known gap (recorded 2026-12-11):** until CI exists, nothing *blocks* a vulnerable Rust crate:
  Dependabot alerts arrive after the fact and usually do not cover RustSec "unsound" or
  "unmaintained" notices. Planned for B8: CI checks every `Cargo.lock` entry against OSV and runs
  `pnpm audit`, and both fail the build on any advisory. Until then, the B4 lockfile gates are
  the check.
- **Lesson:** an image scan only sees what its package metadata describes. Every added tool also
  gets an OSV check of its exact version, including its bundled libraries where possible.

**"Zero known vulnerabilities" is a point-in-time result, not a guarantee.** When a new finding
appears, work in the affected environment pauses until a fixed version is available or the user
decides otherwise.

## Consequences
- The Mac stays clean, apart from Docker volumes and images, which take disk space only until removed.
- The real-app feedback loop is slower: a push plus a few minutes of build time. If that becomes a
  problem late in the project, a temporary host `rustup` (removed with `rustup self uninstall`) can
  be proposed as an explicit exception.
- Linux symlink behaviour differs slightly from macOS, so the macOS CI job is required before
  calling a core feature verified.
- Contributors get a reproducible environment with no setup beyond Docker.
- Without the Linux desktop libraries, the `src-tauri` crate does not compile in the container.
  Application logic therefore belongs in Tauri-free crates (`knowledge-link-core`, and a planned
  `knowledge-link-app` for services and the database), which are fully testable in the container.
  `src-tauri` stays a thin wiring layer, compiled only by the macOS CI job. ADR-0001 records
  this three-crate layout.
- The FSEvents watcher cannot be exercised in the container (Linux uses inotify). The watcher logic
  is tested behind a trait, and real FSEvents behaviour is checked in the manual macOS tests.
