# Adding Languages

How to extend the component for new languages (Node.js, Java, etc.).

## Overview

Each language needs a configuration file in `languages/` that defines:
- System packages needed
- Dependency files and install commands
- Build commands
- Runtime binary and libraries to copy to distroless

## Language Configuration Template

Create `languages/<language>.yml`:

```yaml
# =============================================================================
# <Language> Language Configuration
# =============================================================================

.language-config:
  variables:
    # ── System Dependencies ─────────────────────────────────────────────────
    # Packages to install in deps-base stage (Alpine apk packages)
    SYSTEM_PACKAGES: "ca-certificates dumb-init"

    # ── Dependency Management ───────────────────────────────────────────────
    # Files needed to install dependencies
    DEP_FILES: "package.json package-lock.json"

    # Base install command (all dependencies)
    INSTALL_CMD: "npm ci"

    # Flag to add for production-only install
    INSTALL_PROD_FLAG: "--omit=dev"

    # ── Build ───────────────────────────────────────────────────────────────
    # Command to build the application
    BUILD_CMD: "npm run build"

    # Paths to cache for faster builds
    CACHE_PATHS: "/root/.npm"

    # ── Runtime (what to copy to distroless) ────────────────────────────────
    # Path to runtime binary in builder image
    RUNTIME_BINARY: "/usr/local/bin/node"

    # Shared libraries needed by the runtime
    SHARED_LIBS: "/usr/lib/libstdc++.so.6 /usr/lib/libgcc_s.so.1"

    # ── Application Artifacts ───────────────────────────────────────────────
    # Directories to copy from builder to production
    APP_ARTIFACT_PATHS: "dist public"

    # Production dependencies directory
    PROD_DEP_PATH: "node_modules"
```

## Step-by-Step: Adding Node.js

### 1. Create `languages/node.yml`

```yaml
# =============================================================================
# Node.js Language Configuration
# =============================================================================

.language-config:
  variables:
    SYSTEM_PACKAGES: "ca-certificates dumb-init"
    DEP_FILES: "package.json package-lock.json"
    INSTALL_CMD: "npm ci"
    INSTALL_PROD_FLAG: "--omit=dev"
    BUILD_CMD: "npm run build"
    CACHE_PATHS: "/root/.npm"
    RUNTIME_BINARY: "/usr/local/bin/node"
    SHARED_LIBS: "/usr/lib/libstdc++.so.6 /usr/lib/libgcc_s.so.1"
    APP_ARTIFACT_PATHS: "dist public"
    PROD_DEP_PATH: "node_modules"
```

### 2. Update `template.yml` Inputs

Add `node` to the language options:

```yaml
language:
  type: string
  description: "Application language / runtime"
  options: [bun, node]  # Added node
  default: bun
```

### 3. Add Default Builder Image

Update the `builder_image` description or add a node-specific default:

```yaml
builder_image:
  type: string
  description: "Builder image. Use node:20-alpine for Node.js, oven/bun:x-alpine for Bun"
  default: ""  # No default, require explicit
```

### 4. Test

```yaml
# .gitlab-ci.yml for Node.js app
include:
  - component: .../df-factory/template@main
    inputs:
      language: node
      builder_image: "node:20-alpine"
      registry: registry.example.com/my-node-app
      entrypoint: "dist/index.js"
```

## Step-by-Step: Adding Java

Java is different because:
- Uses JAR files instead of interpreted scripts
- Distroless Java images have JRE built-in
- No need to copy runtime binary

### 1. Create `languages/java.yml`

```yaml
# =============================================================================
# Java Language Configuration
# =============================================================================

.language-config:
  variables:
    SYSTEM_PACKAGES: "ca-certificates"  # No dumb-init for Java
    DEP_FILES: "pom.xml"  # Or build.gradle for Gradle
    INSTALL_CMD: "mvn dependency:go-offline"
    INSTALL_PROD_FLAG: ""  # Not applicable for Maven
    BUILD_CMD: "mvn package -DskipTests"
    CACHE_PATHS: "/root/.m2/repository"
    RUNTIME_BINARY: ""  # JRE is in distroless image
    SHARED_LIBS: ""     # Not needed
    APP_ARTIFACT_PATHS: "target/*.jar"
    PROD_DEP_PATH: ""   # Dependencies bundled in JAR
```

### 2. Special Handling in `template.yml`

Java needs different logic in STEP 1:

```bash
# In template.yml STEP 1
if [ "$LANG" = "java" ]; then
  NEEDS_MUSL="false"
  ENTRYPOINT_CMD='["java", "-jar", "app.jar"]'
  HEALTHCHECK_CMD='["java", "-cp", "app.jar", "HealthCheck"]'
fi
```

### 3. Different Runtime Image

Java should use distroless Java, not static:

```yaml
inputs:
  language: java
  builder_image: "maven:3.9-eclipse-temurin-21-alpine"
  runtime_image: "gcr.io/distroless/java21-debian12"
```

## Variable Reference

| Variable | Purpose | Example (Bun) | Example (Node) | Example (Java) |
|----------|---------|---------------|----------------|----------------|
| `SYSTEM_PACKAGES` | Alpine packages for deps-base | `ca-certificates dumb-init` | `ca-certificates dumb-init` | `ca-certificates` |
| `DEP_FILES` | Files to copy for dependency install | `package.json bun.lock` | `package.json package-lock.json` | `pom.xml` |
| `INSTALL_CMD` | Install all dependencies | `bun install --frozen-lockfile` | `npm ci` | `mvn dependency:go-offline` |
| `INSTALL_PROD_FLAG` | Flag for production-only install | `--production` | `--omit=dev` | (empty) |
| `BUILD_CMD` | Build command | `bun run build` | `npm run build` | `mvn package` |
| `CACHE_PATHS` | Directories to cache | `/root/.bun/install/cache` | `/root/.npm` | `/root/.m2/repository` |
| `RUNTIME_BINARY` | Binary to copy to distroless | `/usr/local/bin/bun` | `/usr/local/bin/node` | (empty for Java) |
| `SHARED_LIBS` | Libraries needed by runtime | `libgcc_s.so.1 libstdc++.so.6` | `libgcc_s.so.1 libstdc++.so.6` | (empty for Java) |
| `APP_ARTIFACT_PATHS` | Directories/files to copy | `src public` | `dist public` | `target/*.jar` |
| `PROD_DEP_PATH` | Production dependencies | `node_modules` | `node_modules` | (empty for Java) |

## Testing Your Language Configuration

1. **Create a test app** with the expected structure
2. **Trace through the logic** manually or use the component
3. **Build both targets** (debug and production)
4. **Verify the container runs** and responds to health checks

```bash
# Test locally
docker build --target production -t test:prod .
docker build --target debug -t test:debug .

# Run and test
docker run -d -p 3000:3000 test:prod
curl http://localhost:3000/health
```

## Checklist for New Languages

- [ ] Create `languages/<language>.yml` with all 10 variables
- [ ] Add language to `options` in `template.yml`
- [ ] Update documentation with builder image recommendation
- [ ] Test with real application
- [ ] Verify production target has no shell
- [ ] Verify debug target has shell
- [ ] Verify health check works
- [ ] Document any language-specific considerations

## Next Steps

- [Configuration Reference](configuration.md) - See all available inputs
- [Architecture](architecture.md) - Understand the 6-stage Dockerfile pattern
