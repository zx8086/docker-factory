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
