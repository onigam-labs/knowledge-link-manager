# ADR-0006: Sensitive-path policy and bounded discovery

Status: Proposed (2026-12-07)

## Decision
- **Deny list** (canonical comparison, by component name and home-relative prefix): `~/.ssh`, `~/.aws`,
  `~/.gnupg`, `~/.config`, `~/Library/Keychains`, `~/Library` (as a whole), `~/.claude` except the
  allow-listed `CLAUDE.md`, `rules/`, `skills/` and `agents/`, plus any `.git`, `.env*`,
  `node_modules`, `.venv`, `venv`, `vendor`, `target`, `dist`, `build`, `.next`, `__pycache__`,
  `credentials`, `secrets` and `*.pem`/`*.key` files. Also `/`, `~` itself, `/System`, `/Volumes`
  roots and the vault itself.
- **Parent rule:** a directory source is rejected by default if it is, or contains (by a bounded
  scan), a denied path. The user can choose file-level links for the Markdown files inside it
  instead. An explicit override is out of MVP scope.
- **Discovery:** read-only and names and metadata only. It never follows symlinks and does not
  cross filesystem devices. Limits are max depth 6, max 5,000 entries and a 2 s time budget per
  project; the UI shows when a limit was hit. Standard locations are checked first, then a bounded
  Markdown scan runs. Discovery classifies results into the nine knowledge types by path rules.
- **Claude configuration:** a shortcut proposes only `~/.claude/CLAUDE.md`, `rules/`, `skills/` and
  `agents/` that exist. The UI labels them as *reference material*, not installed skills.

## Consequences
Some legitimate directories, such as a `docs/` folder that contains a `.env`, will need file-level
links. This is deliberate: the default is secure.
