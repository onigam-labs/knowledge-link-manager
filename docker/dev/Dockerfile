# Knowledge Link Manager: development container (ADR-0007)
#
# Purpose : every development tool (Rust, Node.js, corepack, pnpm) lives here, not on the host Mac.
# Ships   : nothing. The macOS app is built on GitHub Actions, not from this image.
# Base    : Chainguard Wolfi `rust:latest-dev`, pinned by digest.
#           Scanned 2026-12-07 with Docker Scout: 0 known vulnerabilities (527 packages).
# Policy  : this image must scan with 0 known vulnerabilities before it is used.
#           Update a pin only after re-scanning the new version.
#
# Build context is this folder only (docker/dev/), so no project files enter the image.

# --- Base image -------------------------------------------------------------------------
# To update: look up the new digest, scan it, then change it here in a reviewed commit.
ARG BASE_IMAGE=cgr.dev/chainguard/rust:latest-dev@sha256:c44aab4647ba069786809ba744d30ad56bfe480e8e6bff4218dd62d1235af41c

FROM ${BASE_IMAGE}

# --- Pinned Wolfi package versions --------------------------------------------------------
# BLOCKED on purpose: the placeholder below cannot be installed, so the build fails at `apk add`.
# Set the version only after the patched nodejs-26 package is vetted, approved by the user and
# re-scanned (docs/development/dependencies.md). 26.14.0-r0 is affected by the Node security
# release announced for ~2026-12-09 and must not be used.
ARG NODEJS_VERSION=UNVETTED-see-docs-development-dependencies-md
# Corepack: the Node.js project's tool for installing package managers (Wolfi package).
ARG COREPACK_VERSION=0.37.0-r0
# pnpm comes through corepack, NOT from Wolfi's `pnpm` package: Wolfi's 10.33.1 has 18 known
# advisories (2026-12-07). pnpm 11.29.0 has 0 advisories (OSV), is plain JavaScript with no
# install scripts, and is pinned to the npm registry's sha512 fingerprint. Expected: a
# mismatching download fails the build (to be verified once in B2 with a wrong-hash build).
# pnpm 12 was not chosen: it ships native binaries with an embedded
# Node runtime that scanners cannot see, and relies on install scripts.
ARG PNPM_SPEC=pnpm@11.29.0+sha512.d913f9b37cd5fe6780052e809774edabb7bdcf69a6e6d9b8fd3b38bc052fa8a7d891b6c201a38fb504a07ffce2e5e8c262ef54fb8f57db62f22d353a30bc8a96
# cargo-audit was considered and rejected: 0.23.0 bundles libraries with 5 known
# vulnerabilities. Dependency advisories come from GitHub Dependabot alerts instead.

# Package installation needs root. The image switches back to the non-root user below.
USER root

# - `apk upgrade` pulls in any security fixes published after the base image was built.
# - Exact versions are pinned so builds are reproducible.
# - `--no-cache` keeps the package index out of the image.
RUN apk upgrade --no-cache \
 && apk add --no-cache \
      "nodejs-26=${NODEJS_VERSION}" \
      "corepack=${COREPACK_VERSION}"

# Install pnpm into a shared, read-only location, so the non-root user can run it without
# corepack downloading anything at run time (checked by the non-root step below).
ENV COREPACK_HOME=/usr/local/share/corepack \
    COREPACK_ENABLE_DOWNLOAD_PROMPT=0
RUN corepack install --global "${PNPM_SPEC}" \
 && corepack enable --install-directory /usr/local/bin pnpm \
 && chmod -R a+rX "${COREPACK_HOME}"
# From here on, corepack may not download anything: a project asking for a different pnpm
# version makes corepack fail instead of fetching unvetted code (checked in the smoke test below).
# Limits: this covers corepack only. pnpm's own version management is a separate setting, to be
# configured at scaffolding (B4) after checking pnpm 11.29.0's docs, and a project script could
# override this environment variable.
ENV COREPACK_ENABLE_NETWORK=0

# Folders that compose mounts named volumes over. Creating them here, owned by the
# non-root user, lets new volumes inherit that ownership, so the tools can write to them.
ENV CARGO_HOME=/home/nonroot/.cargo \
    PNPM_HOME=/home/nonroot/.local/share/pnpm \
    CARGO_TARGET_DIR=/workspace/target
RUN mkdir -p /workspace/node_modules /workspace/target "${CARGO_HOME}" "${PNPM_HOME}" \
 && chown -R 65532:65532 /workspace "${CARGO_HOME}" /home/nonroot/.local

# Smoke test: fail the build if any required tool is missing or broken.
# The remaining lines enforce approval condition 1 (docs/development/dependencies.md):
# - exactly one Node.js runtime package (`nodejs-26` or a plain `nodejs`; doc/dev subpackages are
#   not counted), and `node` is the pinned version. Corepack's Wolfi package depends on a generic
#   `nodejs`, which nodejs-26 must satisfy;
# - a scratch project asking for a different pnpm (11.28.0) must fail with corepack's
#   network-disabled error, and nothing may be installed. This runs as root, where corepack's
#   folder is writable, so only COREPACK_ENABLE_NETWORK=0 can stop the download. (If corepack's
#   wording differs, the build fails here: read the message and adjust the grep.) The scratch
#   folder exists only in the image build and is removed in the same step.
RUN rustc --version \
 && cargo --version \
 && cargo fmt --version \
 && cargo clippy --version \
 && node --version \
 && corepack --version \
 && pnpm --version | grep -qx '11.29.0' \
 && test "$(apk info | grep -cE '^nodejs(-[0-9]+)?$')" -eq 1 \
 && node --version | grep -qxF "v${NODEJS_VERSION%-r*}" \
 && mkdir /tmp/pm-check && cd /tmp/pm-check \
 && printf '{"packageManager":"pnpm@11.28.0"}\n' > package.json \
 && if out="$(pnpm --version 2>&1)"; then echo "unexpected: pnpm 11.28.0 ran: $out"; exit 1; fi \
 && printf '%s\n' "$out" | grep -qi 'network access disabled' \
 && test -z "$(find "${COREPACK_HOME}" -path '*11.28.0*')" \
 && cd / && rm -r /tmp/pm-check

# Run everything as Chainguard's built-in non-root user (UID 65532).
USER 65532:65532

# Approval condition 1: pnpm must work for the non-root user, with corepack's network access
# disabled and its read-only shared folder. Runs in /tmp so no project package.json applies.
RUN cd /tmp && pnpm --version | grep -qx '11.29.0'

WORKDIR /workspace

# The base image's entrypoint is `rustc`. Replace it so `docker compose run dev <command>`
# runs the given command, and a plain `run` opens a shell.
ENTRYPOINT []
CMD ["bash"]
