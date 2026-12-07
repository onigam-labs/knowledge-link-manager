# syntax=docker/dockerfile:1
#
# Knowledge Link Manager: development container (ADR-0007)
#
# Purpose : every development tool (Rust, Node.js, pnpm) lives here, not on the host Mac.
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
# OPEN: Node.js 26.14.0 is affected by the Node security release announced for ~2026-12-09.
#       Do NOT build until this pin is moved to the patched Wolfi package and re-scanned.
ARG NODEJS_VERSION=26.14.0-r0
# Decided 2026-12-07: pnpm 10 from Wolfi (one trusted, scanned source) instead of pnpm 11 via corepack.
ARG PNPM_VERSION=10.33.1-r0
# Rust advisory scanner, used by `cargo audit`. Pending vetting.
ARG CARGO_AUDIT_VERSION=0.23.0-r1

# Package installation needs root. The image switches back to the non-root user below.
USER root

# - `apk upgrade` pulls in any security fixes published after the base image was built.
# - Exact versions are pinned so builds are reproducible.
# - `--no-cache` keeps the package index out of the image.
RUN apk upgrade --no-cache \
 && apk add --no-cache \
      "nodejs-26=${NODEJS_VERSION}" \
      "pnpm=${PNPM_VERSION}" \
      "cargo-audit=${CARGO_AUDIT_VERSION}"

# Folders that compose mounts named volumes over. Creating them here, owned by the
# non-root user, lets new volumes inherit that ownership, so the tools can write to them.
ENV CARGO_HOME=/home/nonroot/.cargo \
    PNPM_HOME=/home/nonroot/.local/share/pnpm \
    CARGO_TARGET_DIR=/workspace/target
RUN mkdir -p /workspace/node_modules /workspace/target "${CARGO_HOME}" "${PNPM_HOME}" \
 && chown -R 65532:65532 /workspace "${CARGO_HOME}" /home/nonroot/.local

# Smoke test: fail the build if any required tool is missing or broken.
RUN rustc --version \
 && cargo --version \
 && cargo fmt --version \
 && cargo clippy --version \
 && cargo audit --version \
 && node --version \
 && pnpm --version

# Run everything as Chainguard's built-in non-root user (UID 65532).
USER 65532:65532
WORKDIR /workspace

# The base image's entrypoint is `rustc`. Replace it so `docker compose run dev <command>`
# runs the given command, and a plain `run` opens a shell.
ENTRYPOINT []
CMD ["bash"]
