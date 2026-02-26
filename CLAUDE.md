# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

GitLab CI/CD component that generates and builds Docker images using a golden path pattern. Teams include this component in their `.gitlab-ci.yml` rather than writing Dockerfiles.

## Architecture

**6-Stage Golden Path Pattern:**
1. `deps-base` — Alpine base with system dependencies (ca-certificates, dumb-init)
2. `deps-dev` — All dependencies installed (for building)
3. `deps-prod` — Production dependencies only
4. `builder` — Build application, clean artifacts
5. `production` — DHI distroless runtime with only what's needed (no shell)
6. `debug` — Extends production with shell for troubleshooting

**Auto-Environment Detection (enforced, no input needed):**
| Branch/Trigger | Target | Shell Access |
|----------------|--------|--------------|
| `main`/`master` or tag | `production` | No (distroless) |
| Everything else (develop, staging, feature, MRs) | `debug` | Yes (busybox) |

**File Structure:**
```
├── template.yml           # Language-agnostic orchestrator
├── languages/
│   └── bun.yml           # Bun-specific variables (all pinned)
├── Dockerfile.reference  # Documents expected generated output
├── src/                  # Test app for validation
└── docs/plans/           # Design docs
```

**How it works:**
1. Template includes `languages/$[[ inputs.language ]].yml`
2. Main job `extends: .language-config` to inherit variables
3. Variables flow to script as environment variables

## Pinned Versions (in languages/bun.yml)

| Setting | Value |
|---------|-------|
| Bun | 1.3.9 |
| Runtime | dhi.io/static:20230311 |
| Build | Conditional: runs `bun run build` only if script exists |
| Artifacts | src, public (directories auto-created if missing) |
| Port | 3000 |

## Resilience Features

- **Optional lockfile**: `bun.lock` uses wildcard pattern, won't fail if missing
- **Conditional build**: Only runs `build` script if it exists in package.json
- **Auto-create directories**: Artifact paths (`src`, `public`) are created if missing
- **Customizable build**: Teams can override with `build_cmd` input

## Inputs

```yaml
inputs:
  language: bun                           # Only option currently
  language_version: "1.3.9"               # Bun version (default: 1.3.9)
  runtime_image: "dhi.io/static:20230311" # Distroless base (default: DHI)
  entrypoint: "src/index.ts"              # App entry file (default: src/index.ts)
  port: "3000"                            # App port (default: 3000)
  build_cmd: ""                           # Override build command (optional)
  registry: registry.example.com          # Must be explicit (no default)
  registry_user: $MY_USER                 # Optional if public
  registry_password: $MY_PASS             # Optional if public
```

All base images (dhi.io, oven/bun) are public. No auth required to pull.

## Adding a New Language

1. Create `languages/<language>.yml` with `.language-config` variables
2. Add language to `options: [bun, <language>]` in template.yml
3. No changes needed to orchestrator logic
