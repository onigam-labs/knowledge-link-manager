# Threat model (initial)

Status: **Draft, Stage A**. The controls below are planned, not implemented, except the
dev-container controls in T16, which are configured but not yet built or tested.
Method: STRIDE-style per asset, informed by OWASP secure coding guidance, NIST SSDF and CWE
filesystem weaknesses (CWE-22 path traversal, CWE-59 link following, CWE-367 TOCTOU, CWE-73 external
control of file name). This is not a compliance claim. Last revised: 2026-12-07.

## Assets

1. **Source content**: the user's project files, docs and `~/.claude` material. Highest value. Loss is irreversible.
2. **Vault content**: the user's existing Obsidian notes and `.obsidian/` configuration.
3. **Sensitive files near sources**: `.env`, `~/.ssh`, `~/.aws`, credentials, `.git` internals.
4. **Registry database**: paths and metadata. Paths can reveal private information.
5. **Export files**: contain absolute paths.

## Trust boundaries

| Boundary | Untrusted side |
|---|---|
| WebView → Rust IPC | All command arguments, including paths returned from the native dialog |
| Filesystem → app | Directory contents, names, symlinks, permissions, concurrent changes by other processes (including Obsidian, git, sync tools) |
| Import file → app | The entire JSON document |
| Database → app | Rows may be stale relative to the filesystem. Treat them as claims and re-verify. |

## Actors

- **The user**, who can make mistakes: picks the wrong folder, selects a parent of `~`, moves sources.
- **Other local processes**: Obsidian, sync clients, git checkout, editors. They change files between check and use.
- **A crafted import file or repository**: a malicious repo can contain symlinks, odd names or deep trees, and can be registered as a project.
- **Compromised WebView content**: XSS through rendered file names or paths. Mitigated by the CSP, React escaping and no remote content.

A local attacker who already runs code as the user is out of scope. They can already do anything the app can.

## Threats and planned controls

| # | Threat | STRIDE | Impact | Planned controls |
|---|---|---|---|---|
| T1 | Removal deletes the source or a directory (recursive delete, link followed) | Tampering | Critical | Unlink only. Never call `remove_dir_all`. lstat check that the destination is a symlink, registered, inside the vault, and pointing to the registered target. Removal re-reads immediately before unlink. Tests prove the source survives. |
| T2 | Destination escapes the vault (`..`, absolute path, symlinked ancestor) | Tampering / EoP | High | Component-wise validation. Reject `..`, root and prefix components. lstat every existing ancestor from the canonical vault root and reject symlinks. Compare with `Path::starts_with` on canonical components, never string prefixes. |
| T3 | Overwriting an existing note, folder or link at the destination | Tampering | High | `symlink()` fails atomically with `EEXIST`. No pre-delete. Repair `rename` only over a re-verified managed link. |
| T4 | TOCTOU: an ancestor or the destination is swapped between validation and operation | Tampering | Medium | Minimize the window. Re-verify after the operation. Use atomic primitives (`symlink` EEXIST, `rename`). Planned hardening: dirfd-relative `*at` calls with `O_NOFOLLOW` (ADR-0003). The residual risk is documented. |
| T5 | Circular links (source contains the vault, or the vault contains the source) make Obsidian or discovery recurse | DoS | Medium | Reject a source that is an ancestor or descendant of the canonical vault root. Discovery does not follow symlinks and has depth and entry limits. |
| T6 | Linking sensitive data into the vault, so it is indexed by Obsidian or synced to the cloud | Info disclosure | High | Sensitive-path deny list (ADR-0006). Reject parents that contain denied paths by default. Directory-link exposure warning. Cloud-sync warning for synced vaults (ADR-0006). Offer file-level links for mixed directories. |
| T7 | Discovery reads too much (whole home, huge trees, network volumes) | DoS / Info | Medium | Bounded: max depth, max entries and a time budget. Skip denied and dependency directories. Never follow symlinks. Read metadata and names only, never content. |
| T8 | A malicious import creates links to arbitrary paths or escapes the vault | Tampering | High | Strict schema with unknown-field rejection and a size limit. Every entry goes through the same validators. A preview is required. Nothing is linked without per-entry approval. |
| T9 | IPC abuse: the WebView calls commands with crafted paths | EoP | High | No `fs` or `shell` plugins. Narrow capabilities. Every command validates in Rust, and connection operations take IDs, not raw paths, wherever possible. |
| T10 | XSS in the WebView through file names or paths | Tampering | Medium | Strict CSP with no remote origins and no `unsafe-eval`. React escaping only, with no `dangerouslySetInnerHTML`. Markdown is never rendered. |
| T11 | Database and filesystem divergence after a crash mid-operation | Integrity | Medium | Operation journal plus reconciliation at startup (ADR-0005). The UI surfaces any divergence instead of auto-fixing it. |
| T12 | Silent "repair" points a link at the wrong data | Tampering | Medium | Never auto-repair. Repair needs a user-selected source, a preview and approval. |
| T13 | Logs, exports or errors leak secrets or contents | Info disclosure | Medium | Never store contents. Sanitize error details (no env, no file contents). Warn that exported paths may be private. |
| T14 | User edits a linked file in Obsidian, believing it is a copy | Tampering (user) | Medium | A persistent, plain-language disclosure that links are not read-only and not isolated. Shown at onboarding, at link approval and in Settings. |
| T15 | Supply-chain compromise via dependencies | All | High | Minimal dependency set. Vet every package before install. Lockfiles committed. GitHub Dependabot alerts; `pnpm audit` in CI (planned); OSV re-checks of the tools in the dev image (see `docs/development/dependencies.md`). Actions pinned by SHA. |
| T16 | Compromised dependency in the dev container reaches the host | EoP | **High** (until the allow-list mount design below is in place; then re-assess) | Dev container (ADR-0007), configured in `compose.yml` and `docker/dev/Dockerfile`, not yet built or tested: non-root user; all Linux capabilities dropped; no-new-privileges; memory, CPU and process limits; base image pinned by digest; no home, SSH or Docker-socket mounts and no credentials inside. Only the repository is mounted, and these paths in it are **read-only**: `.git`, `compose.yml`, `docker/`, `CLAUDE.md`, `AGENTS.md`, `docs/`, `.claude/`, `.vscode/`. Compose is always run as `docker compose -f compose.yml --env-file /dev/null`, so a planted override or `.env` is ignored. Host tools (VS Code and AI coding agents such as Claude Code and Codex) are closed while a container runs; afterwards the session check listed in `CLAUDE.md` is run on the host before reopening them (a git status plus case-insensitive searches for nested or bare git repositories and for agent instruction or config files). This is detection, not prevention; `safe.bareRepository=explicit` in the host git config is recommended. Outbound network from the container is not restricted. The dev server is published on `127.0.0.1` only. **Residual risk:** container code can still change other files, including git-ignored ones, that host tools might act on; the dependencies of the pinned Wolfi packages are resolved at build time (the built image is scanned). The read-only list is a deny-list and does not cover everything host tools read (e.g. `compose.yaml`, `.mcp.json`, `CLAUDE.local.md`, `AGENTS.override.md`, `AGENTS.md`/`CLAUDE.md` in subfolders, `*.code-workspace`, nested `node_modules` or `.git`); planted agent instructions are caught only by the user's check before reopening the folder. **Decided 2026-12-07; design approved 2026-12-11 (ADR-0007, Option B):** the repository is entirely read-only in the everyday `dev` and `ui` services (only Docker volumes are writable); a separate `write` service, used only with the user's approval and followed by the session check, updates lockfiles and formatting. Implemented and verified at the start of B4; expected rating afterwards: Medium (residual risk limited to approved `write` runs and CI). |
| T17 | CI workflow abuse in a public repo (malicious PR, token misuse) | EoP / Tampering | Medium | `permissions: contents: read`. No secrets. Use `pull_request`, never `pull_request_target`, for untrusted code. Actions pinned by SHA. Release builds run only by manual trigger from `main`. |
| T18 | Personal data leaked through the public repo (paths, emails, real vault names in fixtures or docs) | Info disclosure | Low | Synthetic fixtures only, placeholder paths in docs, and a noreply commit email recommended. Reviewers check new fixtures. |

## Residual risks (accepted for MVP, to document for users)

- Without `*at` syscalls there is a short TOCTOU window. Another local process could swap a
  destination ancestor for a symlink between validation and `symlink()`. Post-operation
  verification detects this, but it cannot prevent the link from being created there.
- Linked content is fully writable through Obsidian (T14 is mitigated by disclosure only).
- Sync tools such as iCloud or Obsidian Sync may handle symlinks inconsistently. This is outside the app's control.

## Review triggers

Update this model when adding import/export, the watcher, any new Tauri plugin, any new platform,
or any command that takes a raw path, and when the dev container's mounts, the compose invocation
or the host tools used on the repository change.
