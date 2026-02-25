# Variable Simplification Design

## Summary

Simplify `bun.yml` from 17 variables to 10 by removing redundancy and deriving values in `template.yml`. Also fixes COPY instruction bug.

## Bug Fix

**Problem:** Line 398 in template.yml generates invalid Dockerfile:
```bash
COPY --from=builder ... 2>/dev/null || true  # Invalid syntax
```

**Solution:** Remove shell redirection. If artifact paths don't exist, the build should fail (misconfiguration).

## Variable Changes

### Removed Variables (derived in template.yml)

| Old Variable | New Location |
|--------------|--------------|
| `BUILDER_IMAGE` | Derived from `BUN_IMAGE` |
| `RUNTIME_COPY_FROM` | Derived from `BUN_IMAGE` |
| `INSTALL_PROD_CMD` | Derived: `${INSTALL_CMD} ${INSTALL_PROD_FLAG}` |
| `NEEDS_MUSL` | Hardcoded `true` for bun in template |
| `DEFAULT_PORT` | Use input `port` directly |
| `ENV_VARS` | Derived from `port` input |
| `BUILD_CLEANUP` | Moved to template (constant for all languages) |

### New bun.yml (10 variables)

```yaml
.language-config:
  variables:
    BUN_IMAGE: "oven/bun:1.3.9-alpine"
    SYSTEM_PACKAGES: "ca-certificates dumb-init"
    DEP_FILES: "package.json bun.lock"
    INSTALL_CMD: "bun install --frozen-lockfile"
    INSTALL_PROD_FLAG: "--production"
    BUILD_CMD: "bun run generate-docs && bun run build"
    CACHE_PATHS: "/root/.bun/install/cache /root/.cache/bun"
    RUNTIME_BINARY: "/usr/local/bin/bun"
    SHARED_LIBS: "/usr/lib/libgcc_s.so.1 /usr/lib/libstdc++.so.6"
    APP_ARTIFACT_PATHS: "src public"
    PROD_DEP_PATH: "node_modules"
```

### Template.yml Derivation Logic

```bash
# Derive from single BUN_IMAGE
BUILDER_IMAGE="${BUN_IMAGE}"
RUNTIME_COPY_FROM="${BUN_IMAGE}"

# Derive prod install from base + flag
INSTALL_PROD_CMD="${INSTALL_CMD} ${INSTALL_PROD_FLAG}"

# Derive ENV_VARS from port input
ENV_VARS="NODE_ENV=production PORT=${APP_PORT} HOST=0.0.0.0"

# Hardcode for bun
NEEDS_MUSL="true"

# Constant (same for all languages)
BUILD_CLEANUP=".git .github node_modules/.cache test/ tests/ ..."
```

## Validation

Tested with mock implementation:
- Debug target: builds, runs, has shell
- Production target: builds, runs, no shell (distroless)
- Both respond correctly to `/health`

## Files Changed

| File | Change |
|------|--------|
| `languages/bun.yml` | Reduce from 17 to 10 variables |
| `template.yml` | Add derivation logic, fix COPY bug |
