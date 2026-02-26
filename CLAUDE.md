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
├── template.yml           # Language-agnostic orchestrator (7-step build process)
├── languages/
│   └── bun.yml           # Bun-specific variables via .language-config
├── Dockerfile.reference  # Documents expected generated output
├── src/                  # Test app for validation
└── docs/plans/           # Design docs
```

**How it works:**
1. Template includes `languages/$[[ inputs.language ]].yml`
2. Main job `extends: .language-config` to inherit language variables
3. Script has 7 steps: language vars → verify base → generate Dockerfile → metadata → tags → flags → build

## Variable Flow

**From inputs (template.yml spec):**
- `builder_image` → BUILDER_IMAGE (e.g., `oven/bun:1.3.9-alpine`)
- `runtime_image` → RUNTIME_IMAGE (e.g., `dhi.io/static:20230311`)
- `port` → APP_PORT, ENV_VARS, HEALTHCHECK_CMD
- `entrypoint` → ENTRYPOINT_CMD
- `build_cmd` → overrides BUILD_CMD if provided

**From language config (languages/bun.yml):**
- `SYSTEM_PACKAGES` → `ca-certificates dumb-init`
- `DEP_FILES` → `package.json bun.lock`
- `INSTALL_CMD` → `bun install --frozen-lockfile`
- `INSTALL_PROD_FLAG` → `--production`
- `BUILD_CMD` → conditional build check
- `CACHE_PATHS` → `/root/.bun/install/cache /root/.cache/bun`
- `RUNTIME_BINARY` → `/usr/local/bin/bun`
- `SHARED_LIBS` → `/usr/lib/libgcc_s.so.1 /usr/lib/libstdc++.so.6`
- `APP_ARTIFACT_PATHS` → `src public`
- `PROD_DEP_PATH` → `node_modules`

**Derived in script (hardcoded):**
- `INSTALL_PROD_CMD` = `${INSTALL_CMD} ${INSTALL_PROD_FLAG}`
- `ENV_VARS` = `NODE_ENV=production PORT=${APP_PORT} HOST=0.0.0.0`
- `NEEDS_MUSL` = `true` (always for Bun)
- `BUILD_CLEANUP` = `.git .github node_modules/.cache test/ tests/ ...`

## Resilience Features

- **Optional lockfile**: `bun.lock` uses wildcard pattern, won't fail if missing
- **Conditional build**: Only runs `build` script if it exists in package.json
- **Auto-create directories**: Artifact paths (`src`, `public`) created via `mkdir -p`
- **Customizable build**: Teams override with `build_cmd` input

## Key Inputs

```yaml
inputs:
  language: bun                           # Only option currently
  builder_image: "oven/bun:1.3.9-alpine"  # Teams can pin own version
  runtime_image: "dhi.io/static:20230311" # Distroless base (default: DHI)
  entrypoint: "src/index.ts"              # App entry file
  port: "3000"                            # App port
  build_cmd: ""                           # Override build command (optional)
  registry: ""                            # Must be explicit (no default)
  registry_user: ""                       # Optional if public
  registry_password: ""                   # Optional if public
  generate_dockerfile: true               # false = use custom Dockerfile (escape hatch)
```

All base images (dhi.io, oven/bun) are public. No auth required to pull.

## Local Validation

No local test commands exist. To validate changes:
1. Push to a branch and run the pipeline
2. Check the generated `Dockerfile.generated` in artifacts
3. Compare against `Dockerfile.reference` for expected output

## Adding a New Language

1. Create `languages/<language>.yml` with `.language-config` job defining all variables
2. Add language to `options: [bun, <language>]` in template.yml spec
3. Update `NEEDS_MUSL` logic in script if language doesn't need musl linker
