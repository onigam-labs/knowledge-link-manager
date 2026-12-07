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
  `cgr.dev/chainguard/rust:latest-dev`, pinned by digest. Node.js 26, pnpm and cargo-audit are
  added from Wolfi's own package repository at pinned versions. See "Base image selection" below.
- **Vulnerability policy:** the image must scan with **zero known vulnerabilities** (Docker
  Scout) before it is used. Pins change only after the new version is re-scanned. CI repeats the
  scan.
- **No Linux desktop libraries** (WebKitGTK/GTK). The `src-tauri` crate is not compiled in the
  container (see "Consequences").
- **User:** a non-root user whose UID/GID matches the host user, so that files the container writes
  into the repo (lockfiles, generated code) are not root-owned.
- **Mounts:** only the repository is bind-mounted, at `/workspace`. There are no home-directory,
  SSH or Docker-socket mounts, and no credentials in the container.
- **Named volumes** hold everything heavy, so none of it lands in the repo folder on the Mac:
  `node_modules`, the Cargo `target/` directory, the Cargo registry/git cache and the pnpm store.
- **Network:** the Vite dev server publishes port 5173 on `127.0.0.1` only. Outbound network is
  used only while installing dependencies.
- **Teardown:** `docker compose down -v`, then `docker image rm <dev image>`, removes everything.
  The source code is unaffected.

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
- Wolfi packages pnpm 10.x only. **Decision: use pnpm 10 from Wolfi** (one trusted, scanned
  source) rather than pnpm 11 via corepack.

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
  `src-tauri` stays a thin wiring layer, compiled only by the macOS CI job. This needs an
  ADR-0001 update when the workspace is scaffolded.
- The FSEvents watcher cannot be exercised in the container (Linux uses inotify). The watcher logic
  is tested behind a trait, and real FSEvents behaviour is checked in the manual macOS tests.
