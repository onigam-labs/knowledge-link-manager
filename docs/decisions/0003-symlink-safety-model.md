# ADR-0003: Symlink safety model and ownership verification

Status: Accepted (2026-12-07). Std-only first; `rustix` is vetted in B3 and, if it passes, the
hardening (step 7) is added before release (Stage F).

## Context
The app creates and removes links inside a user vault. Mistakes can destroy notes or source data,
and other processes may change paths concurrently.

## Decision
1. **Ownership** means a registry row whose (`vault_id`, `destination_relative_path`) matches *and*
   whose stored `source_path` equals `read_link(destination)`. No marker file or xattr is used: there
   is nothing extra to pollute the vault, and xattrs are lost by some sync tools.
2. **Creation** uses `std::os::unix::fs::symlink`, which fails with `EEXIST` instead of overwriting.
   The app never pre-deletes, and it verifies the link afterwards.
3. **Absolute targets.** Link targets are canonical absolute source paths. A vault that moves
   therefore keeps working links, and a source that moves is detectable.
4. **Removal** re-runs the ownership check, lstat-confirms `is_symlink()` and then calls `unlink`
   (`std::fs::remove_file`, which removes the link itself and does not follow it). The app never
   uses `remove_dir`/`remove_dir_all` on connection paths.
5. **Repair/replace** creates a temp link `.<name>.klm-<random>` in the same directory, re-verifies
   that the old link is still the managed one, and then calls `rename(temp, dest)`, which is an
   atomic replace. If anything fails, the temp link is removed and the old link and row stay as they
   were.
6. **Destination validation** is component-wise from the canonical vault root. It rejects `..`,
   absolute and empty components, and any existing ancestor that is a symlink or not a directory.
   It creates missing intermediate directories one level at a time with `create_dir` (not
   `create_dir_all`) and re-checks each one.
7. **Hardening (decided: after vetting, before release):** adopt `rustix` to do steps 4–6 with dirfd-relative calls
   (`openat` with `O_NOFOLLOW|O_DIRECTORY`, `symlinkat`, `readlinkat`, `unlinkat`, `renameat`).
   This closes most of the ancestor-swap TOCTOU window. Without it, the std-only approach has the
   small residual window recorded in the threat model.

## Consequences
The safety-critical code is concentrated in about four functions in `symlink/`, and each gets
dedicated negative tests. Decided path: std-only first, with every rule covered by
negative tests. `rustix` is vetted in B3; if it passes, steps 4–6 move to dirfd-relative calls
before release (Stage F). If it fails vetting, the residual window stays documented in the threat
model and the user decides how to proceed.
