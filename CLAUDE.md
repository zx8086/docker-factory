# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

GitLab CI/CD component that generates and builds Docker images using a golden path pattern. Teams include this component in their `.gitlab-ci.yml` rather than writing Dockerfiles.

## Architecture

**5-Stage Golden Path Pattern:**
1. `deps-base` — Alpine base with system dependencies (ca-certificates, dumb-init)
2. `deps-dev` — All dependencies installed (for building)
3. `deps-prod` — Production dependencies only
4. `builder` — Build application, clean artifacts
5. `production` — DHI distroless runtime with only what's needed

**File Structure:**
```
├── template.yml           # Orchestrator component
├── languages/
│   └── bun.yml           # Bun-specific config (pinned 1.3.9, DHI default)
├── Dockerfile.reference  # Documents expected generated output
└── docs/plans/           # Design and implementation docs
```

**Language Configuration:**
- Each language gets its own `languages/<lang>.yml`
- Template includes via `include: local: 'languages/$[[ inputs.language ]].yml'`
- Currently supported: `bun` (port 3000, outputs src/dist/public)

## Pinned Versions (Golden Path)

| Setting | Value | Location |
|---------|-------|----------|
| Bun | 1.3.9 | `template.yml:237` |
| DHI image | dhi.io/static | `template.yml:238` |
| DHI tag | 20230311 | `template.yml:239` |
| Build command | `bun run generate-docs && bun run build` | `template.yml:248` |
| TELEMETRY_MODE | otlp | `template.yml:260` |

**Single input:** `language: bun` — everything else is hardcoded for consistency.

**No version inputs** — teams get the tested golden path. Update versions in one place when bumping.

## Job Produced

- `$[[ inputs.job_name ]]` — BuildKit multi-platform build

## Adding a New Language

1. Create `languages/<language>.yml` with required variables
2. Add language to `options:` in template.yml
