# Knowledge Link Manager

A local-first macOS desktop app that connects Markdown files living in your project folders to an
[Obsidian](https://obsidian.md) vault, using symbolic links. Your files stay where they are and
remain the source of truth. The vault only points to them.

> **Status: early development (pre-alpha). There is nothing to download or run yet.**
> Planning (Stage A) is done, and its design decisions are still open for feedback. Stage B
> (foundation) is in progress: the containerized development environment is designed but not yet
> built. See [Project status](#project-status) and [Feedback](#feedback-issues-and-security).

This is an independent open-source project. It is not affiliated with or endorsed by Obsidian.

## What it will do

- Register an Obsidian vault and the project folders you want to connect.
- Discover Markdown knowledge sources in those folders (for example `README.md`, `docs/` and
  Claude Code configuration), read-only, with depth and size limits.
- Show you each proposed connection. **Nothing is linked until you approve it.**
- Create file and folder symlinks inside the vault, so the documents appear in Obsidian.
- Keep checking that the links are healthy, and report broken or changed ones.
- Repair a broken link only after you pick the new source and approve a preview.
- Remove a connection by unlinking only the symlink the app created. Your source files are never
  moved, copied, edited or deleted.

The app is designed to have no network access, cloud service, telemetry or AI integration.

## Safety model (summary)

Symlinks are powerful, so the planned design is conservative (none of this is implemented yet):

- The app never deletes recursively and never deletes a source.
- It never overwrites an existing file, folder or link in the vault.
- Destinations are validated component by component, to keep every link inside the vault. A narrow
  race with other programs changing folders at the same moment remains; it is documented in the
  threat model, and each operation is re-checked afterwards.
- Sensitive locations (for example `~/.ssh`, `.env` files, credentials) are on a deny list and are
  not offered for linking.
- Edits you make in Obsidian change the original files. Linked notes are not copies, and the app
  says so before you link anything.

Details: [threat model](docs/security/threat-model.md) and the
[architecture decisions](docs/decisions/README.md).

## Planned stack

Tauri 2, React and TypeScript (Vite, Tailwind), Rust, and SQLite. The filesystem logic lives in a
Rust library with no Tauri dependency, so it can be tested on its own. See the
[system overview](docs/architecture/system-overview.md).

## Development

Development happens **entirely inside a Docker container**, so contributors install nothing but
Docker and git on their machine. macOS app builds and macOS test runs will happen on GitHub
Actions. See [ADR-0007](docs/decisions/0007-containerized-development.md).

**Not usable yet:** the dev image has not been built or scanned yet. Its pinned tools are vetted,
but the first build waits until the newest one has been public for 7 days (planned for
2026-12-17). The project code itself is not scaffolded yet, so the test and UI commands below do
not work yet either.

Requirements: Docker (Docker Desktop on macOS) and git. Clone with git rather than downloading a
ZIP: the dev container mounts the `.git` folder read-only.

### Working with the container safely

Code that runs in the container (npm packages, build scripts) is not fully trusted, so:

- Always run Compose with an explicit file and no `.env`, as shown below. The repository folder is
  writable from inside the container, and this stops a planted `compose.override.yml`,
  `compose.yaml` or `.env` from being used. The VS Code "Compose Up" buttons run plain
  `docker compose`, so use the terminal instead.
- Inside the container you work as a non-root user, and `.git`, `compose.yml`, `docker/`,
  `CLAUDE.md`, `AGENTS.md`, `docs/`, `.claude/` and `.vscode/` are read-only. Commit, push and
  edit docs on your Mac.
- The shell, test and UI commands build the image first if it does not exist, which downloads
  packages. (The image has not been built yet; see above.)
- Before starting a container, close this folder in VS Code and quit any AI coding agent working on it (Claude Code, Codex). After the session, before reopening them, run on your
  Mac and review anything unexpected:

  ```sh
  GIT_OPTIONAL_LOCKS=0 git status --short --ignored -uall
  find . -iname .git -not -path ./.git | cat -v
  find . -iname HEAD -not -path './.git/*' | cat -v
  find . \( -iname 'AGENTS*.md' -o -iname 'CLAUDE*.md' -o -iname .mcp.json -o -iname .codex \) -not -path ./AGENTS.md -not -path ./CLAUDE.md | cat -v
  ```

  These look for files the container should not have created, especially agent instruction or config files (`AGENTS*.md`, `CLAUDE*.md`, `.mcp.json`, `.codex/`) and planted git repositories, which tools
  on your Mac might act on. Optionally also set `git config --global safe.bareRepository explicit`.
- Everything else in the repository stays writable from the container, and the check above only
  detects changes; it does not prevent them. A stricter design is planned: the repository will be
  read-only in everyday use, with a separate, deliberately used mode for lockfile and formatting
  updates. See the threat model (T16) and
  [ADR-0007](docs/decisions/0007-containerized-development.md).

### Commands

`docker/dc` is a small wrapper that runs `docker compose -f compose.yml --env-file /dev/null` for
you; `docker/dc run --rm dev` is the same as the second command below.

```sh
# Build the dev image (downloads packages; AI agents: ask the user first)
docker compose -f compose.yml --env-file /dev/null build dev

# Open a shell in the container
docker compose -f compose.yml --env-file /dev/null run --rm dev

# Run the Rust tests (once the workspace exists)
docker compose -f compose.yml --env-file /dev/null run --rm dev cargo test --workspace

# UI dev server with a mocked backend (once the frontend exists): http://127.0.0.1:5173
docker compose -f compose.yml --env-file /dev/null --profile ui up ui
```

Remove everything the dev environment created. **This deletes** the containers, the volumes
(caches and `node_modules`, which are rebuilt on demand) and the dev image. Your source code is not
affected:

```sh
docker compose -f compose.yml --env-file /dev/null down --volumes --rmi all
```

The Chainguard base image and Docker's build cache stay until you remove them separately.

### Dependency policy

Every dependency is vetted before it is added: source, known vulnerabilities, maintenance,
license and install scripts. Nothing with a vulnerability known at vetting time is installed. The
dev image must scan with zero known vulnerabilities before it is used, and each added tool is also
checked against the OSV database, because image scans can miss bundled code. This is a
point-in-time result, not a guarantee. Code that cannot be checked (such as pnpm's bundled
libraries) is recorded there as an accepted limitation. The record is in
[dependencies.md](docs/development/dependencies.md).

## Project status

| Stage | Scope | State |
|---|---|---|
| A | Planning: architecture, threat model, ADRs, acceptance criteria | Done; ADRs 0001–0007 accepted, still open for feedback |
| B | Foundation: dev container, scaffolding, CI, database, base UI | In progress |
| C | Core: linking, health checks, repair and removal | Not started |
| D | UI | Not started |
| E | Integration: file watcher, operation journal, import/export | Not started |
| F | Verification and release | Not started |

The detailed checklist is in [progress.md](docs/development/progress.md), and the acceptance
criteria are in [acceptance-criteria.md](docs/testing/acceptance-criteria.md).

## Feedback, issues and security

Issues and ideas are very welcome, even at this early stage:
[open an issue](https://github.com/onigamaru/knowledge-link-manager/issues). Especially useful
right now:

- how you would use this: your workflow, and which notes you would want linked into a vault;
- which Markdown or Claude Code locations the discovery step should look for;
- gaps or mistakes in the [safety model](docs/security/threat-model.md);
- comments on the [architecture decisions](docs/decisions/README.md);
- problems with the development setup or the docs.

The repository is public, so please don't post real vault contents, personal paths, usernames or
secrets in issues. Placeholders such as `~/vault/notes.md` are fine.

**Code:** pull requests are not accepted yet, because the project is not scaffolded and has no
contribution guide. Please open an issue first; that is the best way to help now.

**Security problems:** please report them privately, not in a public issue. See
[SECURITY.md](SECURITY.md), or go straight to
[Security → Report a vulnerability](https://github.com/onigamaru/knowledge-link-manager/security/advisories/new).

## License

Dual-licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option
(`MIT OR Apache-2.0`).
