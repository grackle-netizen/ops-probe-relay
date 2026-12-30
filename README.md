# ops-probe-relay

Containerized health probe and remote task executor.

## Overview

Provides a lightweight, stateless container runtime with dual light and browser profiles for isolated automated command execution.

## Container Profiles

- `light`: Go runtime (`probe-relay`) + CLI utilities (`Dockerfile.light`)
- `browser`: Playwright Chromium + CLI utilities (`Dockerfile.browser`)

## Automation Workflows

- `.github/workflows/container-build.yml` (Container Build): Builds and publishes `ghcr.io/grackle-netizen/ops-probe-relay:light` and `:browser`
- `.github/workflows/run-task.yml` (Run Task): On-demand dispatch runner

## Local Development

```bash
make test
make build
```
