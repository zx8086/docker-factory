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
