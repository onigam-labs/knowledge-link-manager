# Dependencies

Status: **Proposed. None installed.** Audience: developers. Last revised: 2026-12-07.
Every item is vetted (`/vet-package`) and approved before it is added, and versions are pinned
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
| `nodejs-26` | 26.14.0-r0 | Node.js runtime for Vite, React and tests | **Blocked:** affected by the Node security release due ~2026-12-09. Move to the patched package and re-scan before building. |
| `pnpm` | 10.33.1-r0 | Package manager (pnpm 10 decided over pnpm 11 via corepack) | Vet before build |
| `cargo-audit` | 0.23.0-r1 | Rust advisory scanner | Vet before build |

**No Linux desktop libraries** (WebKitGTK/GTK) are installed. `src-tauri` is compiled only on the
macOS CI runner (ADR-0007).

**Policy:** the built image must scan with zero known vulnerabilities before it is used.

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
| `pnpm/action-setup` | pnpm on CI runners, same major version as the container (pnpm 10). Vet before use. |
| Rust toolchain | Preinstalled `rustup` on GitHub-hosted runners; pin via `rust-toolchain.toml` |
| `cargo-audit` | Rust advisory scan. In the container from Wolfi; on CI runners, vet the install method. |

Workflow permissions: `contents: read`. No secrets (unsigned builds).
