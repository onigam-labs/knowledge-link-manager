# Security policy

## Reporting a vulnerability

Please report security problems **privately** through GitHub:
[Security → Report a vulnerability](https://github.com/onigamaru/knowledge-link-manager/security/advisories/new).
Do not open a public issue for them. If the private form is not available to you, open an issue
that only asks for a private contact, with no details.

Useful details: what is affected (file or component), how to reproduce it, and the impact you
expect. Please do not include real vault contents, personal paths or secrets; placeholders are fine.

This is a volunteer project. Reports are read and answered on a best-effort basis.

## Scope

The project is pre-alpha. There is no released app yet. In scope today:

- the development container definition (`compose.yml`, `docker/dev/Dockerfile`);
- the documented design and threat model (`docs/`), including gaps in the planned safety model.

Once the app exists, its filesystem operations (creating, repairing and removing symlinks) will be
the most important area. CI workflows will be in scope once they are added.

Out of scope:

- problems in upstream projects (the Chainguard base image, Node.js, corepack, pnpm, Obsidian):
  please report those to the project concerned;
- an attacker who can already run code as the user on the same machine (see the threat model).
