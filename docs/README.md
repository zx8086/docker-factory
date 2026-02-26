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
