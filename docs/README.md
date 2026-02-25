# df-factory - Docker Build Component

A GitLab CI/CD component that generates optimized, secure Docker images using a golden path pattern. Teams include this component instead of writing Dockerfiles.

## Why Use This Component?

| Without Component | With Component |
|-------------------|----------------|
| Write & maintain Dockerfiles | No Dockerfile needed |
| Inconsistent security practices | DHI distroless by default |
| Manual multi-stage optimization | 6-stage golden path |
| Each team reinvents caching | BuildKit caching built-in |
| Shell access in production | No shell in production |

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

That's it. The component:
1. Generates an optimized 6-stage Dockerfile
2. Builds with BuildKit caching
3. Pushes to your registry
4. Auto-selects production (no shell) or debug (has shell) based on branch

## Documentation

| Document | Description |
|----------|-------------|
| [Getting Started](getting-started.md) | Step-by-step setup guide |
| [Configuration](configuration.md) | All inputs and options |
| [Architecture](architecture.md) | How the component works |
| [Adding Languages](adding-languages.md) | Extend for new languages |

## Supported Languages

| Language | Status | Builder Image |
|----------|--------|---------------|
| Bun | Supported | `oven/bun:x.x.x-alpine` |
| Node | Planned | `node:x.x-alpine` |
| Java | Planned | `eclipse-temurin:x-alpine` |

## Auto Environment Detection

| Branch/Trigger | Target | Shell Access |
|----------------|--------|--------------|
| `main`/`master` or tag | `production` | No (distroless) |
| Everything else | `debug` | Yes (busybox) |

## Security Features

- **DHI Distroless**: Production images have no shell, package manager, or utilities
- **Non-root user**: Runs as UID 65532
- **dumb-init**: Proper PID 1 signal handling
- **SLSA Level 3**: Build provenance labels
- **Health checks**: Built-in container health monitoring

## File Structure

```
df-factory/
├── template.yml           # Main component (GitLab CI)
├── languages/
│   └── bun.yml           # Bun-specific configuration
├── .gitlab-ci.yml        # Example usage
└── docs/
    ├── README.md         # This file
    ├── getting-started.md
    ├── configuration.md
    ├── architecture.md
    └── adding-languages.md
```

## License

Internal use only.
