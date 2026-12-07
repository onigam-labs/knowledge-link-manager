# ADR-0007: Containerized development, macOS builds on GitHub Actions

Status: Accepted (2026-12-07). The user decided this. Image versions are chosen at vetting in Stage B.

## Context
The maintainer does not want development toolchains or libraries installed on their Mac. The
whole environment must be easy to destroy and recreate. The product, however, is a **macOS**
desktop app, and a Linux container cannot build or run a macOS `.app`. The project will be a
public open-source repository.

## Decision

### 1. All development happens in one Docker dev container
- **Image:** the official `rust` Debian image, plus Node.js copied from the official `node` image
  (LTS line) and pnpm pinned through the `packageManager` field. Both base images are pinned by
  tag *and* digest. Exact versions are picked when the images are vetted.
- **System packages (inside the image only):** the Tauri 2 Linux build prerequisites, which are
  needed just to compile the `src-tauri` crate: webkit2gtk-4.1, GTK 3, librsvg, the appindicator
  dev packages, build-essential, pkg-config and libssl. They come from Debian's official
  repositories.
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

## Consequences
- The Mac stays clean, apart from Docker volumes and images, which take disk space only until removed.
- The real-app feedback loop is slower: a push plus a few minutes of build time. If that becomes a
  problem late in the project, a temporary host `rustup` (removed with `rustup self uninstall`) can
  be proposed as an explicit exception.
- Linux symlink behaviour differs slightly from macOS, so the macOS CI job is required before
  calling a core feature verified.
- Contributors get a reproducible environment with no setup beyond Docker.
- The FSEvents watcher cannot be exercised in the container (Linux uses inotify). The watcher logic
  is tested behind a trait, and real FSEvents behaviour is checked in the manual macOS tests.
