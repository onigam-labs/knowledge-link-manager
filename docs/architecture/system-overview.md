# System overview

Status: **Planned** (Stage A). Nothing described here is implemented yet.
Audience: developers. Last revised: 2026-12-07.

## Purpose

Knowledge Link Manager registers an Obsidian vault and a set of external project directories. It
discovers Markdown knowledge sources in them, read-only. It then creates symbolic links from the
vault to the sources the user approves, and keeps checking that those links stay healthy. The
original files are never moved, copied or edited.

## Context

```text
┌──────────────────────── macOS user session ─────────────────────────┐
│                                                                      │
│  ┌───────────── Knowledge Link Manager (Tauri) ─────────────┐        │
│  │  WebView: React UI  ──invoke──▶  Rust commands            │        │
│  │                                   │                       │        │
│  │                       app services (workflows)            │        │
│  │                        │            │          │          │        │
│  │              knowledge-link-core   SQLite   notify watcher│        │
│  └────────────────────────┼────────────┼──────────┼──────────┘        │
│                           │            │          │                   │
│      Obsidian vault ◀─symlink─┐   app data dir    FSEvents            │
│      (destination)            │                                       │
│                               └── project dirs / ~/.claude (sources)  │
│  Obsidian app reads the vault independently (no integration).         │
└──────────────────────────────────────────────────────────────────────┘
```

There is no network, cloud, telemetry or AI integration.

## Layers

| Layer | Location | Responsibility | Must not |
|---|---|---|---|
| Presentation | `src/features/*`, `src/components`, `src/layouts` | Screens, forms, a11y, state display | Touch the filesystem; hold business rules beyond form validation |
| Frontend services | `src/services` | Typed `invoke` wrappers, error mapping | Contain logic beyond transport |
| Commands | `src-tauri/src/commands` | Deserialize and validate IPC input, map errors to `AppError` | Contain workflows |
| Application services | `src-tauri/src/services` | Workflows: register vault/project, create/repair/remove connection, health sweep, import/export; reconciliation; activity logging | Perform raw filesystem mutation (delegate to core) |
| Persistence | `src-tauri/src/database` | Migrations, repositories, operation journal | Know about the UI |
| Watcher | `src-tauri/src/services/monitor` | `notify` + debouncer, periodic reconciliation timer | Repair anything |
| Core domain | `crates/knowledge-link-core` | Path validation, symlink create/remove/replace, health classification, discovery, sensitive-path policy | Depend on Tauri, SQLite or serde-to-frontend types |
| Platform | `crates/knowledge-link-core/src/platform` | `unix`/macOS implementations behind a small trait; Windows stub returns `Unsupported` | Leak platform types upward |

## Proposed directory structure

This follows the spec, with these adjustments: `src-tauri/src/lib.rs` is the Tauri 2 entry point,
`main.rs` stays thin, the watcher lives in `services/monitor`, and the operation journal is part of
`database`.

```text
knowledge-link-manager/
├── Cargo.toml                    # workspace: src-tauri, crates/*
├── package.json, pnpm-lock.yaml, vite.config.ts, tsconfig*.json
├── index.html
├── src/
│   ├── main.tsx, App.tsx
│   ├── components/ui/            # shadcn/ui-generated accessible primitives
│   ├── components/               # StatusBadge, PathDisplay, ConfirmDialog, EmptyState…
│   ├── layouts/AppShell.tsx      # sidebar + content
│   ├── features/{onboarding,dashboard,vaults,projects,connections,discovery,claude,activity,settings}/
│   ├── hooks/                    # useAsync, useHealthEvents
│   ├── services/                 # api.ts (invoke wrappers), errors.ts
│   ├── types/                    # DTOs mirrored from Rust
│   └── tests/                    # setup, invoke mock helpers
├── src-tauri/
│   ├── Cargo.toml, build.rs, tauri.conf.json
│   ├── capabilities/default.json
│   └── src/{main.rs,lib.rs,error.rs,state.rs}
│       ├── commands/{vaults,projects,connections,discovery,activity,settings,config_io}.rs
│       ├── services/{vault,project,connection,health,reconcile,config_io,monitor}.rs
│       └── database/{mod,migrations,repo_*}.rs + migrations/0001_init.sql
├── crates/knowledge-link-core/
│   ├── src/{lib.rs,errors/,validation/,symlink/,health/,discovery/,platform/,policy/}
│   └── tests/                    # integration tests on tempdirs
├── docs/{architecture,security,development,testing,user-guide,decisions}/
├── .github/workflows/ci.yml
└── CLAUDE.md, README.md, ROADMAP.md, CHANGELOG.md, SECURITY.md, CONTRIBUTING.md
```

The project does not get its own `.claude/rules|skills|agents` yet, because the user's global
profiles already cover them. Add project-local ones only when a project-specific rule cannot go in
`CLAUDE.md`.

## Key flows

**Create connection** (see ADR-0005 for the journal):
1. Validate source in core: it exists, it is canonical, it is not sensitive, and it is not an
   ancestor or descendant of the vault.
2. Validate destination in core: it is relative, it has no `..` or absolute components, each existing
   ancestor is a real directory (lstat) inside the canonical vault root, and the final path does not
   exist.
3. Check for duplicates: the same source is already linked in this vault, or the destination is
   already registered.
4. Journal `pending_create`, then call `symlink()`, which fails with `EEXIST` rather than overwrite.
5. Re-verify with `read_link` and `symlink_metadata`. Insert the connection, complete the journal and
   log the activity.

**Remove connection**: verify that the destination is a symlink (lstat), is registered, is inside
the vault, and points to the registered source. Then `unlink` it, and only it. Never use
`remove_dir_all`.

**Repair**: the user picks a new source and sees a preview, then approves it. The new source is
validated, a temporary sibling symlink is created and then atomically `rename`d over the old link
after re-verifying it. If any step fails, the old link and the old database row stay unchanged.

**Health**: classify each connection from `symlink_metadata`, `read_link` and `metadata` of the
target. Triggers are startup, after each mutation, debounced FS events, the periodic timer
(default 5 min, configurable) and manual runs.

## Health classification

| Status | Condition (evaluated in order) |
|---|---|
| Permission denied | lstat/readlink/stat fails with `EACCES`/`EPERM` |
| Link missing | Destination does not exist |
| Destination conflict | Destination exists but is not a symlink |
| Target mismatch | Symlink target ≠ registered source path |
| Source unavailable | Target matches, source path does not exist (moved/unmounted) |
| Broken | Target matches, source exists, but resolution fails (e.g. loop, `ELOOP`) or type changed (file↔dir) |
| Healthy | Target matches, source exists, type matches registration |
| Unknown | Never checked or unexpected I/O error |

## Cross-platform

The MVP supports macOS only. All symlink calls go through `platform::LinkOps`. On non-Unix targets
the core compiles, but mutations return `CoreError::UnsupportedPlatform`. Windows will need its own
design later (developer-mode symlinks or junctions).
