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

| Image | Purpose | Notes |
|---|---|---|
| `rust` (official, Debian) | Dev image base: rustc, cargo, clippy, rustfmt | Pinned by tag + digest |
| `node` (official, LTS line) | Node binaries copied into the dev image | Pinned by tag + digest. pnpm pinned through `packageManager`. |

System packages inside the image (Debian official repositories): Tauri 2 Linux prerequisites
(webkit2gtk-4.1, GTK 3, librsvg, appindicator, libssl dev packages, build-essential, pkg-config).
Check the exact list against the Tauri 2 prerequisites documentation at build time.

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
| `pnpm/action-setup` | pnpm install on runners (vet; alternatively use corepack if the Node LTS line ships it) |
| Rust toolchain | Preinstalled `rustup` on GitHub-hosted runners; pin via `rust-toolchain.toml` |
| `cargo-audit` | Rust advisory scan (vet; installed in CI and in the container only) |

Workflow permissions: `contents: read`. No secrets (unsigned builds).
