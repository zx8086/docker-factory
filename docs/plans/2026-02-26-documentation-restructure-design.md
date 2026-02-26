# Documentation Restructure Design

**Date:** 2026-02-26
**Status:** Approved
**Author:** Claude + Simon

## Problem

The current documentation (5 separate files) explains each piece in isolation but doesn't show how they connect:
- How inputs flow into the generated Dockerfile
- How `template.yml` merges with `languages/*.yml`
- What happens at each pipeline step (STEP 0-7)

Target audience: DevOps/Platform Engineers who need to understand, configure, and extend the component.

## Solution

Consolidate into two files:
1. **README.md** - Quick start only (~50 lines)
2. **REFERENCE.md** - Complete technical reference (single searchable document)

### Files to Remove (content moves to REFERENCE.md)
- `getting-started.md`
- `configuration.md`
- `architecture.md`
- `adding-languages.md`

## README.md Structure

```
# Docker Build Component

One-liner description.

## Why Use This?

| Without | With |
|---------|------|
| ... | ... |

## Quick Start

\`\`\`yaml
# Minimal .gitlab-ci.yml example
\`\`\`

## Documentation

→ See [REFERENCE.md](REFERENCE.md) for complete documentation.
```

**Goal:** Get someone building in under 2 minutes.

## REFERENCE.md Structure

### 1. Overview (~20 lines)
- ASCII diagram showing the flow: `.gitlab-ci.yml` → Docker Factory → Image
- One paragraph on golden path pattern
- Auto-environment detection table (main→production, else→debug)

### 2. Data Flow (~80 lines)
**Purpose:** Show exactly how inputs become Dockerfile lines.

ASCII diagram:
```
INPUTS                    LANGUAGE CONFIG              DOCKERFILE
─────────────────────     ──────────────────           ──────────────────
builder_image ─────────────────────────────────────► FROM (deps-base)
                          SYSTEM_PACKAGES ──────────► apk add ...
port ──────────────────────────────────────────────► EXPOSE, ENV PORT=
entrypoint ────────────────────────────────────────► CMD [...]
```

Trace table showing specific examples:
| If you set... | It appears in... |
|---------------|------------------|
| `port: 8080` | `EXPOSE 8080`, `ENV PORT=8080`, `HEALTHCHECK ... :8080/health` |
| `entrypoint: "src/app.ts"` | `CMD ["/usr/local/bin/bun", "src/app.ts"]` |

### 3. Pipeline Execution (~100 lines)
**Purpose:** Explain what happens at each step.

| Step | What Happens | Key Code |
|------|--------------|----------|
| before_script | Registry auth, BuildX setup | `docker login ...` |
| STEP 0 | Validate inputs | `if [ -z "$registry" ]; then exit 1` |
| STEP 1 | Load language vars | `INSTALL_PROD_CMD="${INSTALL_CMD} ${INSTALL_PROD_FLAG}"` |
| STEP 2 | Verify base image | `docker pull "$RUNTIME_IMAGE"` |
| STEP 3 | Generate Dockerfile | (main generation logic) |
| STEP 4 | Extract metadata | `jq .name package.json` |
| STEP 5 | Compute tags | SHA, branch, version, latest |
| STEP 6 | Build flags | Cache, target selection, labels |
| STEP 7 | Build & push | `docker buildx build --push` |

### 4. Generated Dockerfile (~120 lines)
**Purpose:** Annotated reference showing what each stage does and which variable controls it.

```dockerfile
# ┌─────────────────────────────────────────────────────────────┐
# │ Stage 1: deps-base                                          │
# │ FROM: inputs.builder_image                                  │
# │ Installs: SYSTEM_PACKAGES from languages/bun.yml            │
# └─────────────────────────────────────────────────────────────┘
FROM oven/bun:1.3.9-alpine AS deps-base
...
```

Stage-by-stage explanation:
1. **deps-base** - Alpine + system deps
2. **deps-dev** - All dependencies (for building)
3. **deps-prod** - Production dependencies only
4. **builder** - Build app, clean artifacts
5. **production** - Distroless runtime (no shell)
6. **debug** - Production + shell (for troubleshooting)

### 5. Input Reference (~100 lines)
**Purpose:** Quick lookup table for all inputs.

Grouped by category:
- Language & Runtime (language, builder_image, runtime_image, entrypoint, port)
- Registry (registry, image_name, registry_user, registry_password)
- Tags (custom_tags, tag_latest)
- Build (context, platforms, build_args, build_cmd, cache_enabled)
- Execution (stage, job_name, timeout, allow_failure, push)
- Escape Hatch (generate_dockerfile, dockerfile)

Format:
| Input | Type | Default | Description |
|-------|------|---------|-------------|

### 6. Outputs (~30 lines)
**Purpose:** What the job produces.

`build.env` artifact contents:
| Variable | Example | Description |
|----------|---------|-------------|
| IMAGE_TAG | `registry.example.com/app:abc123` | Full image reference |
| IMAGE_BASE | `registry.example.com/app` | Without tag |
| IMAGE_DIGEST | `sha256:...` | Manifest digest |

Usage in downstream jobs example.

### 7. Adding Languages (~80 lines)
**Purpose:** How to extend for Node.js, Java, etc.

Template:
```yaml
# languages/<language>.yml
.language-config:
  variables:
    SYSTEM_PACKAGES: "..."
    DEP_FILES: "..."
    ...
```

Variable reference table (what each does).

Checklist for new languages.

### 8. Troubleshooting (~40 lines)
**Purpose:** Common problems and solutions.

| Problem | Cause | Solution |
|---------|-------|----------|
| "exec format error" | Wrong platform | Use Alpine-based builder_image |
| Health check fails | App not listening | Expose `/health` on correct port |
| Build fails on lockfile | Missing bun.lock | Run `bun install` locally or remove lockfile requirement |

## Implementation Plan

1. Create `docs/REFERENCE.md` with all 8 sections
2. Trim `docs/README.md` to quick-start only
3. Delete old files: `getting-started.md`, `configuration.md`, `architecture.md`, `adding-languages.md`
4. Update any internal links

## Success Criteria

- [ ] Single `REFERENCE.md` covers all technical details
- [ ] Data flow diagram shows input → Dockerfile mapping
- [ ] Pipeline steps explained with actual code
- [ ] Annotated Dockerfile shows which variable controls each line
- [ ] DevOps engineer can understand full system from one document
