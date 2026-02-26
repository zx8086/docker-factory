# Documentation Restructure Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Consolidate 5 documentation files into 2 (README.md + REFERENCE.md) showing end-to-end data flow.

**Architecture:** Keep README.md as quick-start entry point (~50 lines). Create REFERENCE.md as single comprehensive technical reference with 8 sections covering data flow, pipeline execution, and generated Dockerfile with annotations.

**Tech Stack:** Markdown, ASCII diagrams

---

## Task 1: Create REFERENCE.md with Section 1 (Overview)

**Files:**
- Create: `docs/REFERENCE.md`

**Step 1: Create file with header and Overview section**

```markdown
# Docker Build Component Reference

Complete technical reference for the Docker Factory GitLab CI/CD component.

**Quick links:** [Data Flow](#2-data-flow) | [Pipeline Steps](#3-pipeline-execution) | [Generated Dockerfile](#4-generated-dockerfile) | [Inputs](#5-input-reference) | [Outputs](#6-outputs) | [Adding Languages](#7-adding-languages) | [Troubleshooting](#8-troubleshooting)

---

## 1. Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│  YOUR .gitlab-ci.yml                                                    │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ include:                                                          │  │
│  │   - component: .../df-factory/template@main                       │  │
│  │       inputs: { language: bun, port: 3000, registry: ... }        │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                              │                                          │
│                              ▼                                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ DOCKER FACTORY COMPONENT                                          │  │
│  │                                                                   │  │
│  │  template.yml ────extends────► languages/bun.yml                  │  │
│  │       │                              │                            │  │
│  │       │         ┌────────────────────┘                            │  │
│  │       ▼         ▼                                                 │  │
│  │  ┌─────────────────────────────────────────────────────────────┐  │  │
│  │  │ GENERATES 6-STAGE DOCKERFILE                                │  │  │
│  │  │ deps-base → deps-dev → deps-prod → builder → prod → debug   │  │  │
│  │  └─────────────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                              │                                          │
│                              ▼                                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ OUTPUT: Secure distroless image pushed to your registry           │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

The component implements a **golden path pattern**: teams include the component instead of writing Dockerfiles. It generates an optimized 6-stage multi-stage Dockerfile with BuildKit caching, distroless production images, and proper signal handling.

### Auto-Environment Detection

| Branch/Trigger | Target Stage | Shell Access | Use Case |
|----------------|--------------|--------------|----------|
| `main`, `master`, or git tag | `production` | No (distroless) | Production deployments |
| Everything else (develop, feature/*, MRs) | `debug` | Yes (busybox) | Development, troubleshooting |

---
```

**Step 2: Verify file created**

Run: `head -50 docs/REFERENCE.md`
Expected: Shows the Overview section with ASCII diagram

**Step 3: Commit**

```bash
git add docs/REFERENCE.md
git commit -m "docs: add REFERENCE.md with Overview section"
```

---

## Task 2: Add Section 2 (Data Flow)

**Files:**
- Modify: `docs/REFERENCE.md`

**Step 1: Append Data Flow section**

```markdown
## 2. Data Flow

How inputs from `.gitlab-ci.yml` and language config combine to generate the Dockerfile.

### Variable Sources

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│ YOUR INPUTS              LANGUAGE CONFIG              DERIVED            DOCKERFILE     │
│ (.gitlab-ci.yml)         (languages/bun.yml)          (in script)        (generated)    │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                         │
│ builder_image ──────────────────────────────────────────────────────► FROM (deps-base)  │
│                                                                                         │
│                          SYSTEM_PACKAGES ────────────────────────────► apk add ...      │
│                                                                                         │
│                          DEP_FILES ──────────────────────────────────► COPY pkg.json    │
│                                                                                         │
│                          INSTALL_CMD ─────┬──────────────────────────► RUN bun install  │
│                          INSTALL_PROD_FLAG┴──► INSTALL_PROD_CMD ─────► RUN ... --prod   │
│                                                                                         │
│                          BUILD_CMD ──────────────────────────────────► RUN bun build    │
│                                                                                         │
│                          CACHE_PATHS ────────────────────────────────► --mount=cache    │
│                                                                                         │
│ port ──────────────────────────────────────► ENV_VARS ───────────────► ENV PORT=...     │
│                                            ► HEALTHCHECK_CMD ────────► HEALTHCHECK      │
│                                                                      ► EXPOSE           │
│                                                                                         │
│ entrypoint ────────────────────────────────► ENTRYPOINT_CMD ─────────► CMD [...]        │
│                                                                                         │
│                          RUNTIME_BINARY ─────────────────────────────► COPY /usr/local/ │
│                          SHARED_LIBS ────────────────────────────────► COPY /usr/lib/   │
│                          APP_ARTIFACT_PATHS ─────────────────────────► COPY src/ pub/   │
│                          PROD_DEP_PATH ──────────────────────────────► COPY node_mod/   │
│                                                                                         │
│ runtime_image ──────────────────────────────────────────────────────► FROM (production) │
│                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### Trace Examples

| If you set... | It appears in... |
|---------------|------------------|
| `port: 8080` | `EXPOSE 8080`, `ENV PORT=8080`, `HEALTHCHECK ... localhost:8080/health` |
| `entrypoint: "src/app.ts"` | `CMD ["/usr/local/bin/bun", "src/app.ts"]` |
| `builder_image: "oven/bun:1.2.0-alpine"` | `FROM oven/bun:1.2.0-alpine AS deps-base` |
| `build_cmd: "bun run compile"` | `RUN bun run compile` (overrides language default) |

### Language Config Variables

These come from `languages/bun.yml` and are inherited via `extends: .language-config`:

| Variable | Bun Value | Purpose |
|----------|-----------|---------|
| `SYSTEM_PACKAGES` | `ca-certificates dumb-init` | Alpine packages for deps-base |
| `DEP_FILES` | `package.json bun.lock` | Files needed for dependency install |
| `INSTALL_CMD` | `bun install --frozen-lockfile` | Install all dependencies |
| `INSTALL_PROD_FLAG` | `--production` | Flag for production-only install |
| `BUILD_CMD` | `if grep -q '"build"' package.json; then bun run build; fi` | Conditional build |
| `CACHE_PATHS` | `/root/.bun/install/cache /root/.cache/bun` | BuildKit cache mounts |
| `RUNTIME_BINARY` | `/usr/local/bin/bun` | Binary to copy to distroless |
| `SHARED_LIBS` | `/usr/lib/libgcc_s.so.1 /usr/lib/libstdc++.so.6` | Libraries for runtime |
| `APP_ARTIFACT_PATHS` | `src public` | Directories to copy from builder |
| `PROD_DEP_PATH` | `node_modules` | Production dependencies directory |

---
```

**Step 2: Verify section added**

Run: `grep -n "## 2. Data Flow" docs/REFERENCE.md`
Expected: Shows line number where section exists

**Step 3: Commit**

```bash
git add docs/REFERENCE.md
git commit -m "docs: add Data Flow section to REFERENCE.md"
```

---

## Task 3: Add Section 3 (Pipeline Execution)

**Files:**
- Modify: `docs/REFERENCE.md`

**Step 1: Append Pipeline Execution section**

```markdown
## 3. Pipeline Execution

The `docker-build` job runs these steps in sequence:

### before_script: Setup

```bash
# 1. Registry authentication (if credentials provided)
echo "$registry_password" | docker login -u "$registry_user" --password-stdin registry.example.com

# 2. BuildX setup for multi-platform builds
docker context create builder-ctx
docker buildx create --use --name enterprise-builder --driver docker-container
docker buildx inspect --bootstrap
```

### STEP 0: Validate Required Inputs

```bash
if [ -z "$registry" ]; then
  echo "ERROR: 'registry' input is required"
  exit 1
fi
```

**Fails if:** `registry` input is empty.

### STEP 1: Load Language Variables

```bash
# From inputs
LANG="bun"
RUNTIME_IMAGE="dhi.io/static:20230311"
APP_PORT="3000"
BUILDER_IMAGE="oven/bun:1.3.9-alpine"

# Derived from language config
INSTALL_PROD_CMD="${INSTALL_CMD} ${INSTALL_PROD_FLAG}"
# → "bun install --frozen-lockfile --production"

ENV_VARS="NODE_ENV=production PORT=${APP_PORT} HOST=0.0.0.0"

HEALTHCHECK_CMD='["/usr/local/bin/bun", "--eval", "fetch(\"http://localhost:${APP_PORT}/health\")..."]'
ENTRYPOINT_CMD='["/usr/local/bin/bun", "src/index.ts"]'
```

### STEP 2: Verify Base Image (Optional)

```bash
if [ "$verify_base_image" = "true" ]; then
  docker pull "$RUNTIME_IMAGE" || exit 1
fi
```

Only runs if `verify_base_image: true`.

### STEP 3: Generate Dockerfile

Generates the 6-stage Dockerfile. See [Section 4](#4-generated-dockerfile) for full annotated output.

Key logic:
- Lockfiles use wildcard (`bun.lock*`) to handle missing files gracefully
- `BUILD_CMD` only runs if `"build"` script exists in package.json
- `mkdir -p` ensures artifact directories exist before COPY

### STEP 4: Extract Metadata

```bash
# From package.json (using jq or grep fallback)
META_NAME=$(jq -r '.name' package.json)        # → "my-app"
META_VERSION=$(jq -r '.version' package.json)  # → "1.2.3"
META_DESCRIPTION=$(jq -r '.description' package.json)
BUILD_DATE=$(date -u +'%Y-%m-%dT%H:%M:%SZ')
VCS_REF="${CI_COMMIT_SHORT_SHA}"
```

### STEP 5: Compute Image Tags

```bash
IMAGE_BASE="registry.example.com/my-app"

# Always added:
--tag ${IMAGE_BASE}:${CI_COMMIT_SHORT_SHA}     # abc1234

# Branch builds:
--tag ${IMAGE_BASE}:${CI_COMMIT_BRANCH}        # develop

# Default branch only:
--tag ${IMAGE_BASE}:${META_VERSION}            # 1.2.3
--tag ${IMAGE_BASE}:latest                     # latest (if tag_latest: true)

# Git tags:
--tag ${IMAGE_BASE}:${CI_COMMIT_TAG}           # v1.2.3
```

### STEP 6: Build Flags

```bash
# Build args (metadata for labels)
--build-arg BUILD_DATE=2026-02-26T12:00:00Z
--build-arg VCS_REF=abc1234
--build-arg SERVICE_NAME=my-app
--build-arg SERVICE_VERSION=1.2.3

# Cache (registry-based)
--cache-from type=registry,ref=${IMAGE_BASE}:buildcache
--cache-to type=registry,ref=${IMAGE_BASE}:buildcache,mode=max

# Target selection (automatic)
if [ "$CI_COMMIT_BRANCH" = "$CI_DEFAULT_BRANCH" ] || [ -n "$CI_COMMIT_TAG" ]; then
  --target production    # No shell
else
  --target debug         # Has shell
fi
```

### STEP 7: Build & Push

```bash
docker buildx build \
  --file "Dockerfile.generated" \
  --platform "linux/amd64" \
  --tag registry.example.com/my-app:abc1234 \
  --tag registry.example.com/my-app:develop \
  --build-arg BUILD_DATE=... \
  --cache-from type=registry,ref=...:buildcache \
  --target debug \
  --push \
  "."
```

### Outputs

Saved to `build.env` artifact for downstream jobs:

```bash
IMAGE_BASE=registry.example.com/my-app
IMAGE_TAG=registry.example.com/my-app:abc1234
IMAGE_DIGEST=sha256:...
BUILD_LANGUAGE=bun
BUILD_RUNTIME_IMAGE=dhi.io/static:20230311
BUILD_DHI_ENABLED=true
```

---
```

**Step 2: Verify section added**

Run: `grep -n "## 3. Pipeline Execution" docs/REFERENCE.md`
Expected: Shows line number where section exists

**Step 3: Commit**

```bash
git add docs/REFERENCE.md
git commit -m "docs: add Pipeline Execution section to REFERENCE.md"
```

---

## Task 4: Add Section 4 (Generated Dockerfile)

**Files:**
- Modify: `docs/REFERENCE.md`

**Step 1: Append Generated Dockerfile section**

```markdown
## 4. Generated Dockerfile

Annotated reference showing what each stage does and which variable controls each line.

```dockerfile
# syntax=docker/dockerfile:1
# Generated by docker-build component | bun | DHI distroless

# ═══════════════════════════════════════════════════════════════════════════════
# STAGE 1: deps-base
# Source: inputs.builder_image
# Purpose: Alpine base with system dependencies
# ═══════════════════════════════════════════════════════════════════════════════
FROM oven/bun:1.3.9-alpine AS deps-base
#    └── inputs.builder_image
WORKDIR /app
RUN --mount=type=cache,target=/var/cache/apk,sharing=locked \
    --mount=type=cache,target=/var/lib/apk,sharing=locked \
    apk update && apk upgrade --no-cache && \
    apk add --no-cache ca-certificates dumb-init && \
#                      └── SYSTEM_PACKAGES from languages/bun.yml
    rm -rf /var/cache/apk/*

# ═══════════════════════════════════════════════════════════════════════════════
# STAGE 2: deps-dev
# Purpose: Install ALL dependencies (for building)
# ═══════════════════════════════════════════════════════════════════════════════
FROM deps-base AS deps-dev
COPY package.json ./
#    └── DEP_FILES (required files)
COPY bun.lock* ./
#    └── DEP_FILES (optional lockfile - wildcard won't fail if missing)
RUN --mount=type=cache,target=/root/.bun/install/cache,sharing=locked \
    --mount=type=cache,target=/root/.cache/bun,sharing=locked \
#   └── CACHE_PATHS from languages/bun.yml
    bun install --frozen-lockfile
#   └── INSTALL_CMD from languages/bun.yml

# ═══════════════════════════════════════════════════════════════════════════════
# STAGE 3: deps-prod
# Purpose: Install PRODUCTION dependencies only (smaller)
# ═══════════════════════════════════════════════════════════════════════════════
FROM deps-base AS deps-prod
COPY package.json ./
COPY bun.lock* ./
RUN --mount=type=cache,target=/root/.bun/install/cache,sharing=locked \
    --mount=type=cache,target=/root/.cache/bun,sharing=locked \
    bun install --frozen-lockfile --production
#   └── INSTALL_CMD + INSTALL_PROD_FLAG = INSTALL_PROD_CMD

# ═══════════════════════════════════════════════════════════════════════════════
# STAGE 4: builder
# Purpose: Build application, clean artifacts
# ═══════════════════════════════════════════════════════════════════════════════
FROM deps-dev AS builder
COPY . .
RUN --mount=type=cache,target=/root/.bun/install/cache,sharing=locked \
    --mount=type=cache,target=/root/.cache/bun,sharing=locked \
    if grep -q '"build"' package.json 2>/dev/null; then bun run build; fi
#   └── BUILD_CMD from languages/bun.yml (conditional - only if script exists)
RUN rm -rf .git .github node_modules/.cache test/ tests/ *.test.* *.spec.* \
           *.md docs/ coverage/ .vscode .idea *.log playwright-report/ test-results/
#   └── BUILD_CLEANUP (hardcoded in template.yml)
RUN mkdir -p src public
#   └── Ensures APP_ARTIFACT_PATHS exist before COPY in production stage

# ═══════════════════════════════════════════════════════════════════════════════
# STAGE 5: production
# Source: inputs.runtime_image
# Purpose: Distroless runtime - NO SHELL, minimal attack surface
# ═══════════════════════════════════════════════════════════════════════════════
FROM dhi.io/static:20230311 AS production
#    └── inputs.runtime_image (DHI distroless)

# Runtime binary from builder image
COPY --from=oven/bun:1.3.9-alpine --chown=65532:65532 /usr/local/bin/bun /usr/local/bin/bun
#           └── inputs.builder_image              └── RUNTIME_BINARY

# PID 1 signal handler (graceful shutdown)
COPY --from=deps-base --chown=65532:65532 /usr/bin/dumb-init /usr/bin/dumb-init

# Musl linker (required for Bun)
COPY --from=deps-base --chown=65532:65532 /lib/ld-musl-*.so.1 /lib/

# Shared libraries
COPY --from=deps-base --chown=65532:65532 /usr/lib/libgcc_s.so.1 /usr/lib/
COPY --from=deps-base --chown=65532:65532 /usr/lib/libstdc++.so.6 /usr/lib/
#                                          └── SHARED_LIBS from languages/bun.yml

WORKDIR /app

# Production dependencies
COPY --from=deps-prod --chown=65532:65532 /app/node_modules ./node_modules
#                                              └── PROD_DEP_PATH
COPY --from=deps-prod --chown=65532:65532 /app/package.json ./package.json

# Application code
COPY --from=builder --chown=65532:65532 /app/src ./src
COPY --from=builder --chown=65532:65532 /app/public ./public
#                                            └── APP_ARTIFACT_PATHS

USER 65532:65532
#    └── Non-root user (distroless standard)

ENV NODE_ENV=production PORT=3000 HOST=0.0.0.0
#                            └── inputs.port → ENV_VARS

EXPOSE 3000
#      └── inputs.port

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["/usr/local/bin/bun", "--eval", "fetch('http://localhost:3000/health').then(r=>r.ok?process.exit(0):process.exit(1)).catch(()=>process.exit(1))"]
#                                                                  └── inputs.port → HEALTHCHECK_CMD

ENTRYPOINT ["/usr/bin/dumb-init", "--"]
CMD ["/usr/local/bin/bun", "src/index.ts"]
#                          └── inputs.entrypoint → ENTRYPOINT_CMD

# OCI labels (from STEP 4 metadata extraction)
ARG BUILD_DATE VCS_REF SERVICE_NAME SERVICE_VERSION
LABEL org.opencontainers.image.title="${SERVICE_NAME}" \
      org.opencontainers.image.version="${SERVICE_VERSION}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.revision="${VCS_REF}"

# DHI security labels
LABEL security.dhi.enabled="true" \
      security.dhi.slsa.level="3" \
      security.dhi.vex.enabled="true"

# ═══════════════════════════════════════════════════════════════════════════════
# STAGE 6: debug
# Purpose: Production + shell for troubleshooting (non-production branches)
# ═══════════════════════════════════════════════════════════════════════════════
FROM production AS debug

COPY --from=deps-base /bin/busybox /bin/busybox
COPY --from=deps-base /bin/sh /bin/sh

LABEL security.debug.enabled="true" \
      security.debug.warning="NOT FOR PRODUCTION USE - has shell access"
```

### Stage Summary

| Stage | Base | Purpose | Contains Shell |
|-------|------|---------|----------------|
| deps-base | builder_image (Alpine) | System deps | Yes |
| deps-dev | deps-base | All dependencies | Yes |
| deps-prod | deps-base | Production deps only | Yes |
| builder | deps-dev | Build app, clean | Yes |
| **production** | runtime_image (distroless) | Final image | **No** |
| **debug** | production | + troubleshooting | **Yes** |

---
```

**Step 2: Verify section added**

Run: `grep -n "## 4. Generated Dockerfile" docs/REFERENCE.md`
Expected: Shows line number where section exists

**Step 3: Commit**

```bash
git add docs/REFERENCE.md
git commit -m "docs: add Generated Dockerfile section to REFERENCE.md"
```

---

## Task 5: Add Section 5 (Input Reference)

**Files:**
- Modify: `docs/REFERENCE.md`

**Step 1: Append Input Reference section**

```markdown
## 5. Input Reference

All inputs for the component, grouped by category.

### Language & Runtime

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `language` | string | `bun` | Application language. Options: `bun` |
| `builder_image` | string | `oven/bun:1.3.9-alpine` | Builder image for compilation. Teams can pin their version. |
| `runtime_image` | string | `dhi.io/static:20230311` | Distroless base for production stage. |
| `entrypoint` | string | `src/index.ts` | Application entry file passed to runtime. |
| `port` | string | `3000` | Application port for EXPOSE, ENV, and healthcheck. |

### Registry

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `registry` | string | **required** | Container registry path (e.g., `registry.example.com/my-app`). |
| `image_name` | string | - | Optional path to append to registry. |
| `registry_user` | string | - | Registry username (e.g., `AWS` for ECR). |
| `registry_password` | string | - | Registry password or token. |

### Tags

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `custom_tags` | string | - | Additional tags (space-separated). |
| `tag_latest` | boolean | `true` | Add `latest` tag on default branch. |

**Auto-generated tags:**
- `${CI_COMMIT_SHORT_SHA}` - Always
- `${CI_COMMIT_BRANCH}` (sanitized) - On branch builds
- `${CI_COMMIT_TAG}` - On git tag builds
- `${META_VERSION}` from package.json - On default branch
- `latest` - On default branch if `tag_latest: true`

### Build Configuration

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `context` | string | `.` | Docker build context path. |
| `platforms` | string | `linux/amd64` | Target platform(s). |
| `build_args` | string | - | Extra build args (newline-separated `KEY=VALUE`). |
| `build_cmd` | string | - | Override the language default build command. |
| `cache_enabled` | boolean | `true` | Enable BuildKit registry caching. |
| `cache_image` | string | `${registry}:buildcache` | Remote cache image reference. |
| `push` | boolean | `true` | Push image to registry. |
| `verify_base_image` | boolean | `false` | Pull base image to verify before build. |

### Job Configuration

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `stage` | string | `build` | Pipeline stage for the job. |
| `job_name` | string | `docker-build` | Job name. |
| `timeout` | string | `30 minutes` | Job timeout. |
| `allow_failure` | boolean | `false` | Allow job to fail without failing pipeline. |
| `rules_enabled` | boolean | `true` | Use default branch/MR rules. |

### Escape Hatch

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `generate_dockerfile` | boolean | `true` | Generate golden path Dockerfile. |
| `dockerfile` | string | `Dockerfile` | Path to custom Dockerfile (when `generate_dockerfile: false`). |

**When to use the escape hatch:**
- Complex requirements the component can't handle
- Transitional period during migration
- Custom base image not supported

---
```

**Step 2: Verify section added**

Run: `grep -n "## 5. Input Reference" docs/REFERENCE.md`
Expected: Shows line number where section exists

**Step 3: Commit**

```bash
git add docs/REFERENCE.md
git commit -m "docs: add Input Reference section to REFERENCE.md"
```

---

## Task 6: Add Sections 6-8 (Outputs, Adding Languages, Troubleshooting)

**Files:**
- Modify: `docs/REFERENCE.md`

**Step 1: Append remaining sections**

```markdown
## 6. Outputs

The job exports variables via `build.env` artifact for downstream jobs.

| Variable | Example | Description |
|----------|---------|-------------|
| `IMAGE_TAG` | `registry.example.com/app:abc123` | Full image reference |
| `IMAGE_BASE` | `registry.example.com/app` | Image without tag |
| `IMAGE_DIGEST` | `sha256:a1b2c3...` | Manifest digest (if pushed) |
| `BUILD_LANGUAGE` | `bun` | Language used |
| `BUILD_RUNTIME_IMAGE` | `dhi.io/static:20230311` | Runtime base image |
| `BUILD_DHI_ENABLED` | `true` | Whether DHI distroless is used |

### Using Outputs in Downstream Jobs

```yaml
deploy:
  stage: deploy
  needs:
    - job: docker-build
      artifacts: true
  script:
    - source build.env
    - echo "Deploying $IMAGE_TAG"
    - kubectl set image deployment/app app=$IMAGE_TAG
```

---

## 7. Adding Languages

How to extend the component for new languages (Node.js, Java, etc.).

### Create Language Config

Create `languages/<language>.yml`:

```yaml
# =============================================================================
# <Language> Language Configuration
# =============================================================================

.language-config:
  variables:
    # ── System Dependencies ──────────────────────────────────────────────────
    SYSTEM_PACKAGES: "ca-certificates dumb-init"

    # ── Dependency Management ────────────────────────────────────────────────
    DEP_FILES: "package.json package-lock.json"
    INSTALL_CMD: "npm ci"
    INSTALL_PROD_FLAG: "--omit=dev"

    # ── Build ────────────────────────────────────────────────────────────────
    BUILD_CMD: "npm run build"
    CACHE_PATHS: "/root/.npm"

    # ── Runtime ──────────────────────────────────────────────────────────────
    RUNTIME_BINARY: "/usr/local/bin/node"
    SHARED_LIBS: "/usr/lib/libstdc++.so.6 /usr/lib/libgcc_s.so.1"

    # ── Application ──────────────────────────────────────────────────────────
    APP_ARTIFACT_PATHS: "dist public"
    PROD_DEP_PATH: "node_modules"
```

### Update template.yml

Add language to options:

```yaml
language:
  type: string
  options: [bun, node]  # Add new language here
```

### Variable Reference

| Variable | Purpose | Example (Bun) | Example (Node) |
|----------|---------|---------------|----------------|
| `SYSTEM_PACKAGES` | Alpine packages for deps-base | `ca-certificates dumb-init` | `ca-certificates dumb-init` |
| `DEP_FILES` | Files for dependency install | `package.json bun.lock` | `package.json package-lock.json` |
| `INSTALL_CMD` | Install all dependencies | `bun install --frozen-lockfile` | `npm ci` |
| `INSTALL_PROD_FLAG` | Production-only flag | `--production` | `--omit=dev` |
| `BUILD_CMD` | Build command | `if grep -q '"build"' ...; then bun run build; fi` | `npm run build` |
| `CACHE_PATHS` | BuildKit cache directories | `/root/.bun/install/cache` | `/root/.npm` |
| `RUNTIME_BINARY` | Binary for distroless | `/usr/local/bin/bun` | `/usr/local/bin/node` |
| `SHARED_LIBS` | Libraries for runtime | `libgcc_s.so.1 libstdc++.so.6` | `libgcc_s.so.1 libstdc++.so.6` |
| `APP_ARTIFACT_PATHS` | Dirs to copy to production | `src public` | `dist public` |
| `PROD_DEP_PATH` | Production dependencies | `node_modules` | `node_modules` |

### Checklist

- [ ] Create `languages/<language>.yml` with all variables
- [ ] Add to `options` in `template.yml`
- [ ] Test with real application
- [ ] Verify production target has no shell
- [ ] Verify debug target has shell
- [ ] Verify health check works

---

## 8. Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| `exec format error` | Wrong platform architecture | Use Alpine-based `builder_image` matching target platform |
| Health check fails | App not listening correctly | Ensure app exposes `/health` on the configured `port` |
| `bun.lock: no such file` | Missing lockfile | Run `bun install` locally, or lockfile is optional (uses wildcard) |
| Build fails on `COPY src/` | Directory doesn't exist | Component runs `mkdir -p` - check `APP_ARTIFACT_PATHS` |
| Registry auth fails | Wrong credentials | Verify `registry_user`/`registry_password` in CI/CD variables |
| Cache not working | First build or cache expired | Normal - cache builds up over subsequent runs |
| Image too large | Dev dependencies included | Verify `INSTALL_PROD_FLAG` excludes dev deps |
| Container exits immediately | Missing entrypoint or crash | Check `entrypoint` path exists, review container logs |

### Debug Commands

```bash
# View generated Dockerfile
cat Dockerfile.generated

# Build locally with debug target
docker build --target debug -t test:debug -f Dockerfile.generated .

# Run with shell access
docker run -it --rm test:debug /bin/sh

# Test health endpoint
docker run -d --name test -p 3000:3000 test:debug
curl http://localhost:3000/health

# View container logs
docker logs test
```
```

**Step 2: Verify all 8 sections exist**

Run: `grep -c "^## [0-9]" docs/REFERENCE.md`
Expected: `8`

**Step 3: Commit**

```bash
git add docs/REFERENCE.md
git commit -m "docs: add Outputs, Adding Languages, Troubleshooting sections"
```

---

## Task 7: Update README.md (Trim to Quick Start)

**Files:**
- Modify: `docs/README.md`

**Step 1: Replace with trimmed version**

```markdown
# Docker Build Component

GitLab CI/CD component that generates optimized, secure Docker images. Teams include this component instead of writing Dockerfiles.

## Why Use This?

| Without Component | With Component |
|-------------------|----------------|
| Write & maintain Dockerfiles | No Dockerfile needed |
| Inconsistent security | DHI distroless by default |
| Manual optimization | 6-stage golden path |
| Each team reinvents caching | BuildKit caching built-in |

## Quick Start

```yaml
# .gitlab-ci.yml
include:
  - component: $CI_SERVER_FQDN/your-org/df-factory/template@main
    inputs:
      language: bun
      builder_image: "oven/bun:1.3.9-alpine"
      registry: registry.example.com/my-app
      registry_user: $REGISTRY_USER
      registry_password: $REGISTRY_PASS
      entrypoint: "src/index.ts"
      port: "3000"

stages:
  - build
```

**Requirements:**
- `package.json` with `name` and `version`
- Entry file (default: `src/index.ts`)
- `/health` endpoint returning HTTP 200

## Documentation

**[REFERENCE.md](REFERENCE.md)** - Complete technical reference:
- Data flow (inputs → Dockerfile)
- Pipeline execution (STEP 0-7)
- Generated Dockerfile (annotated)
- All inputs and outputs
- Adding languages
- Troubleshooting

## Auto Environment Detection

| Branch | Target | Shell |
|--------|--------|-------|
| `main`/`master` or tag | production | No |
| Everything else | debug | Yes |
```

**Step 2: Verify README is concise**

Run: `wc -l docs/README.md`
Expected: ~55 lines

**Step 3: Commit**

```bash
git add docs/README.md
git commit -m "docs: trim README.md to quick start, link to REFERENCE.md"
```

---

## Task 8: Remove Old Documentation Files

**Files:**
- Delete: `docs/getting-started.md`
- Delete: `docs/configuration.md`
- Delete: `docs/architecture.md`
- Delete: `docs/adding-languages.md`

**Step 1: Remove files**

```bash
git rm docs/getting-started.md docs/configuration.md docs/architecture.md docs/adding-languages.md
```

**Step 2: Verify removal**

Run: `ls docs/*.md`
Expected: Only `README.md` and `REFERENCE.md`

**Step 3: Commit**

```bash
git commit -m "docs: remove old files (consolidated into REFERENCE.md)"
```

---

## Task 9: Final Verification

**Step 1: Verify documentation structure**

Run: `ls -la docs/*.md`
Expected:
```
docs/README.md
docs/REFERENCE.md
```

**Step 2: Verify REFERENCE.md has all sections**

Run: `grep "^## " docs/REFERENCE.md`
Expected:
```
## 1. Overview
## 2. Data Flow
## 3. Pipeline Execution
## 4. Generated Dockerfile
## 5. Input Reference
## 6. Outputs
## 7. Adding Languages
## 8. Troubleshooting
```

**Step 3: Verify no broken links**

Run: `grep -r "getting-started\|configuration\|architecture\|adding-languages" docs/`
Expected: No matches (all old references removed)

**Step 4: Final commit with summary**

```bash
git add -A
git status  # Verify clean
```

---

## Summary

| Task | Description | Commit |
|------|-------------|--------|
| 1 | Create REFERENCE.md with Overview | `docs: add REFERENCE.md with Overview section` |
| 2 | Add Data Flow section | `docs: add Data Flow section to REFERENCE.md` |
| 3 | Add Pipeline Execution section | `docs: add Pipeline Execution section to REFERENCE.md` |
| 4 | Add Generated Dockerfile section | `docs: add Generated Dockerfile section to REFERENCE.md` |
| 5 | Add Input Reference section | `docs: add Input Reference section to REFERENCE.md` |
| 6 | Add Outputs, Languages, Troubleshooting | `docs: add Outputs, Adding Languages, Troubleshooting sections` |
| 7 | Trim README.md | `docs: trim README.md to quick start, link to REFERENCE.md` |
| 8 | Remove old files | `docs: remove old files (consolidated into REFERENCE.md)` |
| 9 | Final verification | (no commit needed) |
