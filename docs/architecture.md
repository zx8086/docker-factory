# Architecture

How the Docker Build component works internally.

## Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│  YOUR REPOSITORY                                                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  .gitlab-ci.yml                                                         │
│       │                                                                 │
│       │  include:                                                       │
│       │    - component: .../df-factory/template@main                    │
│       │        inputs: { language, builder_image, registry, ... }       │
│       │                                                                 │
│       ▼                                                                 │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │  COMPONENT (template.yml)                                        │   │
│  ├──────────────────────────────────────────────────────────────────┤   │
│  │                                                                  │   │
│  │  include: languages/$[[ inputs.language ]].yml                   │   │
│  │       │                                                          │   │
│  │       ▼                                                          │   │
│  │  ┌────────────────────────────────────────┐                      │   │
│  │  │  languages/bun.yml                     │                      │   │
│  │  │  - SYSTEM_PACKAGES                     │                      │   │
│  │  │  - DEP_FILES, INSTALL_CMD              │                      │   │
│  │  │  - BUILD_CMD, CACHE_PATHS              │                      │   │
│  │  │  - RUNTIME_BINARY, SHARED_LIBS         │                      │   │
│  │  │  - APP_ARTIFACT_PATHS, PROD_DEP_PATH   │                      │   │
│  │  └────────────────────────────────────────┘                      │   │
│  │                                                                  │   │
│  │  docker-build job:                                               │   │
│  │    STEP 1: Language variables                                    │   │
│  │    STEP 2: Verify base image (optional)                          │   │
│  │    STEP 3: Generate Dockerfile                                   │   │
│  │    STEP 4: Extract metadata                                      │   │
│  │    STEP 5: Compute tags                                          │   │
│  │    STEP 6: Build flags                                           │   │
│  │    STEP 7: docker buildx build --push                            │   │
│  │                                                                  │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## The 6-Stage Dockerfile Pattern

The component generates a multi-stage Dockerfile optimized for:
- **Build speed**: Dependency caching, parallel stages
- **Image size**: Only production artifacts in final image
- **Security**: Distroless base, non-root user, no shell

```
┌─────────────────────────────────────────────────────────────────────────┐
│  GENERATED DOCKERFILE STAGES                                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Stage 1: deps-base                                                     │
│  ├── FROM oven/bun:1.3.9-alpine                                         │
│  ├── Install system deps (ca-certificates, dumb-init)                   │
│  └── Base for all other stages                                          │
│       │                                                                 │
│       ├─────────────────┬─────────────────┐                             │
│       ▼                 ▼                 │                             │
│  Stage 2: deps-dev  Stage 3: deps-prod    │                             │
│  ├── All deps       ├── Prod deps only    │                             │
│  └── For building   └── For runtime       │                             │
│       │                   │               │                             │
│       ▼                   │               │                             │
│  Stage 4: builder         │               │                             │
│  ├── COPY source          │               │                             │
│  ├── Run build cmd        │               │                             │
│  └── Clean artifacts      │               │                             │
│       │                   │               │                             │
│       ▼                   ▼               ▼                             │
│  Stage 5: production                                                    │
│  ├── FROM dhi.io/static:20230311 (distroless)                           │
│  ├── COPY bun binary from builder_image                                 │
│  ├── COPY dumb-init from deps-base                                      │
│  ├── COPY musl linker from deps-base                                    │
│  ├── COPY shared libs from deps-base                                    │
│  ├── COPY node_modules from deps-prod                                   │
│  ├── COPY app artifacts from builder                                    │
│  ├── USER 65532:65532 (non-root)                                        │
│  ├── HEALTHCHECK                                                        │
│  └── ENTRYPOINT [dumb-init, bun, src/index.ts]                          │
│       │                                                                 │
│       ▼                                                                 │
│  Stage 6: debug                                                         │
│  ├── FROM production                                                    │
│  ├── COPY busybox, sh from deps-base                                    │
│  └── For dev/staging troubleshooting                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Variable Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│  VARIABLE SOURCES                                                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  .gitlab-ci.yml inputs          languages/bun.yml         Derived       │
│  ────────────────────          ─────────────────          ───────       │
│  builder_image ─────────────────────────────────────► BUILDER_IMAGE     │
│  runtime_image ─────────────────────────────────────► RUNTIME_IMAGE     │
│  port ──────────────────────────────────────────────► APP_PORT          │
│  entrypoint ────────────────────────────────────────► ENTRYPOINT_CMD    │
│                                                                         │
│                                 SYSTEM_PACKAGES ────► (deps-base)       │
│                                 DEP_FILES ──────────► (COPY in deps-*)  │
│                                 INSTALL_CMD ────┬───► (deps-dev)        │
│                                 INSTALL_PROD_FLAG ──► INSTALL_PROD_CMD  │
│                                 BUILD_CMD ──────────► (builder)         │
│                                 CACHE_PATHS ────────► (cache mounts)    │
│                                 RUNTIME_BINARY ─────► (production COPY) │
│                                 SHARED_LIBS ────────► (production COPY) │
│                                 APP_ARTIFACT_PATHS ─► (production COPY) │
│                                 PROD_DEP_PATH ──────► (production COPY) │
│                                                                         │
│                                                       BUILD_CLEANUP     │
│                                                       ENV_VARS          │
│                                                       HEALTHCHECK_CMD   │
│                                                       NEEDS_MUSL        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Auto Environment Detection

The component automatically selects the build target:

```
┌─────────────────────────────────────────────────────────────────────────┐
│  BRANCH/TRIGGER                    TARGET          SHELL ACCESS         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  main, master                  ──► production      No (distroless)      │
│  git tag (v1.0.0)              ──► production      No (distroless)      │
│                                                                         │
│  develop                       ──► debug           Yes (busybox)        │
│  staging                       ──► debug           Yes (busybox)        │
│  feature/*                     ──► debug           Yes (busybox)        │
│  Merge Request                 ──► debug           Yes (busybox)        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Security Architecture

### Production Image (No Shell)

```
┌─────────────────────────────────────────────────────────────────────────┐
│  PRODUCTION IMAGE CONTENTS                                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  /usr/local/bin/bun          Runtime binary                             │
│  /usr/bin/dumb-init          PID 1 signal handler                       │
│  /lib/ld-musl-*.so.1         Musl linker (required for Bun)             │
│  /usr/lib/libgcc_s.so.1      GCC runtime library                        │
│  /usr/lib/libstdc++.so.6     C++ standard library                       │
│  /app/node_modules/          Production dependencies                    │
│  /app/src/                   Application code                           │
│  /app/public/                Static assets                              │
│                                                                         │
│  NOT INCLUDED:                                                          │
│  ✗ /bin/sh, /bin/bash        No shell                                   │
│  ✗ apk, apt                  No package manager                         │
│  ✗ curl, wget                No network tools                           │
│  ✗ ps, top                   No process tools                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Debug Image (Has Shell)

```
┌─────────────────────────────────────────────────────────────────────────┐
│  DEBUG IMAGE CONTENTS (extends production)                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Everything from production, PLUS:                                      │
│                                                                         │
│  /bin/busybox                Multi-call binary with common utilities    │
│  /bin/sh                     Shell for troubleshooting                  │
│                                                                         │
│  Usage:                                                                 │
│  docker exec <container> /bin/sh                                        │
│  docker exec <container> busybox ls -la                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## BuildKit Caching

The component uses BuildKit cache mounts for fast rebuilds:

```dockerfile
# Dependency cache (persists across builds)
RUN --mount=type=cache,target=/root/.bun/install/cache,sharing=locked \
    --mount=type=cache,target=/root/.cache/bun,sharing=locked \
    bun install --frozen-lockfile

# APK cache (persists across builds)
RUN --mount=type=cache,target=/var/cache/apk,sharing=locked \
    apk add --no-cache ca-certificates dumb-init
```

Benefits:
- Dependencies cached between builds
- Only changed layers rebuild
- Significant speedup for incremental builds

## DHI (Docker Hardened Images)

The component uses DHI distroless as the production base:

| Feature | DHI Static | Standard Alpine |
|---------|------------|-----------------|
| Shell | No | Yes |
| Package manager | No | Yes |
| Attack surface | Minimal | Larger |
| CVE exposure | Lower | Higher |
| Image size | ~5MB | ~50MB+ |

DHI labels added to images:
```dockerfile
LABEL security.dhi.enabled="true"
LABEL security.dhi.slsa.level="3"
LABEL security.dhi.vex.enabled="true"
LABEL security.dhi.sbom.format="syft-json"
LABEL security.dhi.cve.sla="7-days"
```

## Health Checks

Built-in health check using Bun's native fetch:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["/usr/local/bin/bun", "--eval",
         "fetch('http://localhost:3000/health').then(r=>r.ok?process.exit(0):process.exit(1)).catch(()=>process.exit(1))"]
```

Your app must expose `/health` returning HTTP 200.

## Next Steps

- [Adding Languages](adding-languages.md) - Extend the component for Node.js, Java, etc.
- [Configuration Reference](configuration.md) - See all available inputs and options
