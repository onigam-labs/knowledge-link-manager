# ADR-0005: Operation journal and reconciliation

Status: Proposed (2026-12-07)

## Context
A SQLite transaction cannot make a filesystem operation atomic. A crash between `symlink()` and
the database insert, or between `unlink()` and the row delete, leaves the two out of step.

## Decision
- A `pending_operations` table records `id, kind (create|remove|repair), vault_id, connection_id NULL,
  destination_relative_path, source_path, previous_source_path NULL, state (pending|done|failed),
  created_at, updated_at`.
- Each workflow writes the journal row first (state `pending`), then performs the filesystem step,
  then commits the registry change and marks the row `done` in one DB transaction.
- At startup, reconciliation inspects each `pending` row against the filesystem and classifies it as
  *completed on disk*, *not applied* or *ambiguous*. It finishes the bookkeeping only when the
  filesystem state exactly matches the intent. Otherwise it shows the row to the user in the UI.
  It never deletes or relinks anything automatically.
- The periodic health sweep also flags registry rows with no link (Link missing) and managed-looking
  links with no row. Those orphans are reported, not adopted.

## Consequences
There is one extra table and a reconciliation service, and the code paths are explicit and testable
by injecting failures between steps.
