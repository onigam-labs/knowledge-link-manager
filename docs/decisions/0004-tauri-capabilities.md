# ADR-0004: Minimal Tauri capabilities

Status: Accepted (2026-12-07), with two changes from the draft: dialogs are opened from Rust, and
the CSP starts without `'unsafe-inline'`. Clarified after B3 vetting (2026-12-07): the fs plugin is
a compiled-in dependency only, and the opener plugin is not registered.

## Context
The WebView is the most exposed part of the app. If code ever ran in it that should not, it must be
able to do as little as possible. Rust does all privileged work.

## Decision
- **Plugins:** `tauri-plugin-dialog` (native folder/file picker and save dialog for export) and
  `tauri-plugin-opener` (reveal registered paths in Finder). **Both are used from Rust only.** No
  `fs`, `shell`, `http` or `sql` plugins are registered. Both were vetted in B3 (2026-12-07,
  `docs/development/dependencies.md`).
- **fs plugin as a dependency only.** `tauri-plugin-dialog` depends on `tauri-plugin-fs`, so its
  code is compiled in. It is **never registered** and gets **no `fs:` permission**. CI checks that
  the capabilities contain no `fs:` entry and that `tauri_plugin_fs::init` is never called.
- **Opener not registered.** "Show in Finder" calls `tauri_plugin_opener::reveal_item_in_dir`
  directly (`NSWorkspace` on macOS, no shell command). The opener plugin is not registered, so the
  WebView has no opener commands at all.
- **Dialogs from Rust.** The frontend calls a named command (for example "pick a project folder"),
  and the Rust command opens the dialog through the plugin's Rust API and receives the path
  directly. Paths chosen by the user never pass through the WebView on their way in. Confirmation
  prompts are in-app UI, followed by an explicit command.
- **Capabilities** in `src-tauri/capabilities/default.json`: `core:default` only, reduced further
  where a default permission is not needed. **No dialog or opener permissions are granted to the
  WebView.**
- **"Open in Finder"** commands take a connection, project or vault **ID**, resolve the path from
  the registry, and reveal it. No arbitrary paths come from the frontend.
- **CSP:** `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:;
  connect-src ipc: http://ipc.localhost`. No `'unsafe-inline'` and no remote origins. If a
  component ever needs inline styles, relax only `style-src`, after the user's approval, and record
  why here.
- **Untrusted input.** Paths returned by a dialog are still untrusted input. They are validated
  like any other path, including the sensitive-path policy (ADR-0006).

## Consequences
- The frontend cannot touch the filesystem, run programs, reach the network or open dialogs
  itself. Every file operation is auditable in Rust.
- Each user action needs its own Rust command, which adds some code.
- The exact plugin Rust APIs, permission identifiers and the minimal `core` permission set must be
  checked against the installed versions at scaffolding (Stage B).
