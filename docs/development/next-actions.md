# Next actions

Last updated: 2026-12-07

## Decided (2026-12-07)

- License: `MIT OR Apache-2.0` (dual). Add `LICENSE-MIT` and `LICENSE-APACHE` in Stage B9.
- `rustix`: std-only first; add rustix hardening (vetted) after the core works (ADR-0003).
- Planning docs committed locally on `main` (not pushed).
- Bundle identifier: `io.github.onigamaru.knowledge-link-manager`
  (app data: `~/Library/Application Support/io.github.onigamaru.knowledge-link-manager/`).
- Remote `origin` = `git@github.com:onigamaru/knowledge-link-manager.git` (public).

## Decisions needed from the user

1. **ADRs 0001–0006:** the user is reviewing them; wait for feedback before marking them Accepted.
2. **GitHub SSH access:** `git ls-remote origin` failed with `Permission denied (publickey)`.
   The user must set up an SSH key for GitHub on the host (their own credentials; Claude does
   not edit `~/.ssh`). The first push needs approval.
3. **Commit email:** the first commit uses a non-noreply address. Before the first push, decide whether
   to switch to GitHub's `noreply` address and amend the (unpushed) commit.

## Then (Stage B)

1. Vet the official `rust` and `node` images (versions + digests) and report.
2. Write the `Dockerfile` and `compose.yml`, then build the container after approval.
3. Vet the Rust and npm dependency set and report; scaffold after approval.
