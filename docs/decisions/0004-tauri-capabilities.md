# ADR-0004: Minimal Tauri capabilities

Status: Proposed (2026-12-07)

## Decision
- Plugins: `tauri-plugin-dialog` (native folder/file picker and save dialog for export) and
  `tauri-plugin-opener`, used **from Rust only** to reveal registered paths in Finder. No `fs`,
  `shell`, `http` or `sql` plugins.
- Capabilities in `src-tauri/capabilities/default.json`: `core:default`, plus only the dialog
  permissions needed (`dialog:allow-open`, `dialog:allow-save`, `dialog:allow-ask`/`confirm` if
  used). Opener permissions are not granted to the WebView.
- "Open in Finder" commands take a connection, project or vault **ID**, resolve the path from the
  registry, and reveal it. No arbitrary paths come from the frontend.
- CSP: `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:;
  connect-src ipc: http://ipc.localhost`. Allowing inline styles is a known compromise for some
  component libraries; remove it if it turns out not to be needed. No remote origins.
- Paths returned by the dialog are untrusted input to Rust commands. They are validated like any
  other path.

## Consequences
The frontend cannot touch the filesystem directly. Every file operation is auditable in Rust.
Exact permission identifiers must be checked against the installed plugin versions in Stage B.
