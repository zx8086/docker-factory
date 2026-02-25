# Bun Golden Path Refactor Design

## Summary

Refactor template.yml to use modular language files with Bun as the initial golden path reference. Extract language-specific configuration to `languages/bun.yml`, keeping template.yml as the orchestrator.

## Decisions

| Decision | Choice |
|----------|--------|
| Default base image | DHI distroless (`dhi.io/static:20230311`) |
| Language file structure | `languages/<language>.yml` per language |
| Alignment | Exact match to proven Dockerfile |
| docker-build.sh | Remove (absorbed into template.yml) |
| Dockerfile | Rename to `Dockerfile.reference` |
| Include mechanism | GitLab `include: local` dynamic include |

## File Structure (After)

```
df-factory/
├── template.yml              # Orchestrator component
├── languages/
│   └── bun.yml              # Bun-specific config
├── Dockerfile.reference      # Documents expected output
├── docs/plans/
│   └── 2026-02-25-bun-golden-path-refactor-design.md
└── CLAUDE.md
```

## template.yml Changes

### Keep
- `language` input with options (currently `[bun]`)
- Registry auth logic (primary, extra, DHI)
- BuildX setup
- Tag computation (auto, branch, semver, custom)
- Build execution with BuildKit
- Hadolint lint job
- Supply chain features (SBOM, provenance)

### Add
```yaml
include:
  - local: 'languages/$[[ inputs.language ]].yml'
```

### Remove
- All `case "$LANG" in` blocks with language-specific variables
- Node, Java-Maven, Java-Gradle case branches

## languages/bun.yml Specification

Extracted from the proven Dockerfile, provides these variables:

```yaml
variables:
  # Builder
  BUILDER_IMAGE: "oven/bun:1.3.9-alpine"
  SYSTEM_PACKAGES: "ca-certificates dumb-init"
  DEP_FILES: "package.json bun.lock"
  MANIFEST_FILE: "package.json"

  # Install & Build
  INSTALL_CMD: "bun install --frozen-lockfile"
  INSTALL_PROD_CMD: "bun install --frozen-lockfile --production"
  BUILD_CMD: "bun run generate-docs && bun run build"
  BUILD_CLEANUP: ".git .github node_modules/.cache test/ tests/ *.test.* *.spec.* *.md docs/ coverage/ .vscode .idea *.log playwright-report/ test-results/"

  # Cache
  CACHE_PATHS: "/root/.bun/install/cache /root/.cache/bun"

  # Runtime (DHI default)
  RUNTIME_IMAGE: "dhi.io/static:20230311"
  RUNTIME_BINARY: "/usr/local/bin/bun"
  RUNTIME_COPY_FROM: "oven/bun:1.3.9-alpine"
  SHARED_LIBS: "/usr/lib/libgcc_s.so.1 /usr/lib/libstdc++.so.6"
  NEEDS_MUSL: "true"

  # Application
  APP_ARTIFACT_PATHS: "src dist public"
  PROD_DEP_PATH: "node_modules"
  DEFAULT_PORT: "3000"
  ENV_VARS: "NODE_ENV=production PORT=3000 HOST=0.0.0.0 TELEMETRY_MODE=otlp"

  # Health & Entrypoint
  HEALTHCHECK_CMD: '["/usr/local/bin/bun", "--eval", "fetch('"'"'http://localhost:3000/health'"'"').then(r=>r.ok?process.exit(0):process.exit(1)).catch(()=>process.exit(1))"]'
  ENTRYPOINT_CMD: '["/usr/local/bin/bun", "src/index.ts"]'
```

## Files to Remove

- `docker-build.sh` — metadata extraction logic already exists in template.yml

## Files to Rename

- `Dockerfile` → `Dockerfile.reference` — kept as documentation of expected generated output

## Future Extensibility

To add a new language:
1. Create `languages/<language>.yml` with the variable set above
2. Add language to `options: [bun, <language>]` in template.yml
3. No changes needed to orchestrator logic
