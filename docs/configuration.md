# Configuration Reference

Complete reference for all component inputs.

## Essential Inputs

These are the inputs you'll typically configure:

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `language` | string | `bun` | Application language/runtime |
| `builder_image` | string | `oven/bun:1.3.9-alpine` | Builder image (teams pin their version) |
| `registry` | string | *required* | Full registry path (e.g., `registry.example.com/my-app`) |
| `registry_user` | string | - | Registry username |
| `registry_password` | string | - | Registry password/token |
| `entrypoint` | string | `src/index.ts` | Application entry file |
| `port` | string | `3000` | Application port |

### Example

```yaml
inputs:
  language: bun
  builder_image: "oven/bun:1.3.9-alpine"
  registry: registry.example.com/my-team/my-app
  registry_user: $REGISTRY_USER
  registry_password: $REGISTRY_PASS
  entrypoint: "src/index.ts"
  port: "3000"
```

## All Inputs

### Language & Runtime

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `language` | string | `bun` | Language/runtime. Options: `bun` |
| `builder_image` | string | `oven/bun:1.3.9-alpine` | Builder image for compilation. Teams should pin their own version. |
| `runtime_image` | string | `dhi.io/static:20230311` | Distroless base for production. Only change if you need a different base. |
| `entrypoint` | string | `src/index.ts` | Application entry file passed to runtime |
| `port` | string | `3000` | Application port for EXPOSE, ENV, and healthcheck |

### Registry

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `registry` | string | - | Full registry path. Can include image name: `registry.example.com/team/app` |
| `image_name` | string | - | Optional: Image path to append to registry. Usually not needed. |
| `registry_user` | string | - | Registry username (e.g., `AWS` for ECR) |
| `registry_password` | string | - | Registry password or token |

### Tags

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `custom_tags` | string | - | Additional tags (space-separated) |
| `tag_latest` | boolean | `true` | Add `latest` tag on default branch |

**Auto-generated tags:**
- `$CI_COMMIT_SHORT_SHA` - Always added
- Branch name (sanitized) - On branch builds
- `$CI_COMMIT_TAG` - When building a git tag
- Version from `package.json` - On default branch
- `latest` - On default branch (if `tag_latest: true`)

### Job Configuration

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `stage` | string | `build` | Pipeline stage for the job |
| `job_name` | string | `docker-build` | Job name |
| `timeout` | string | `30 minutes` | Job timeout |
| `allow_failure` | boolean | `false` | Allow job to fail without failing pipeline |
| `rules_enabled` | boolean | `true` | Use default branch/MR rules |
| `runner_tags` | string | - | Runner tags (comma-separated) |

### Build Configuration

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `context` | string | `.` | Docker build context path |
| `platforms` | string | `linux/amd64` | Target platform(s) |
| `build_args` | string | - | Extra build args (newline-separated `KEY=VALUE`) |
| `cache_enabled` | boolean | `true` | Enable BuildKit layer caching |
| `cache_image` | string | - | Remote cache image for cross-build caching |
| `push` | boolean | `true` | Push image to registry |
| `verify_base_image` | boolean | `false` | Pull base image to verify it exists before build |

### Escape Hatch

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `generate_dockerfile` | boolean | `true` | Generate golden path Dockerfile |
| `dockerfile` | string | `Dockerfile` | Path to custom Dockerfile (when `generate_dockerfile: false`) |

**When to use the escape hatch:**

Only set `generate_dockerfile: false` if:
- You have complex requirements the component can't handle
- You're migrating and need a transitional period
- You need a custom base image not supported

## Environment-Specific Examples

### AWS ECR

```yaml
inputs:
  registry: 123456789.dkr.ecr.eu-central-1.amazonaws.com/my-app
  registry_user: AWS
  registry_password: $ECR_TOKEN  # Generated via aws ecr get-login-password
```

### Docker Hub

```yaml
inputs:
  registry: docker.io/myorg/myapp
  registry_user: $DOCKER_USER
  registry_password: $DOCKER_TOKEN
```

### GitLab Container Registry

```yaml
inputs:
  registry: $CI_REGISTRY_IMAGE
  registry_user: $CI_REGISTRY_USER
  registry_password: $CI_REGISTRY_PASSWORD
```

### Google Container Registry

```yaml
inputs:
  registry: gcr.io/my-project/my-app
  registry_user: _json_key
  registry_password: $GCP_SERVICE_ACCOUNT_KEY
```

## Overriding Job Properties

You can override any job property by redefining the job:

```yaml
include:
  - component: .../df-factory/template@main
    inputs:
      language: bun
      registry: registry.example.com/my-app

# Override rules and tags
docker-build:
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
    - if: '$CI_MERGE_REQUEST_ID'
  tags:
    - docker-runner
```

## Outputs

The job exports these variables via `build.env` artifact:

| Variable | Example | Description |
|----------|---------|-------------|
| `IMAGE_TAG` | `registry.example.com/my-app:abc123` | Full image reference |
| `IMAGE_BASE` | `registry.example.com/my-app` | Image without tag |
| `IMAGE_DIGEST` | `sha256:...` | Image digest (if pushed) |
| `BUILD_LANGUAGE` | `bun` | Language used |
| `BUILD_RUNTIME_IMAGE` | `dhi.io/static:20230311` | Runtime base image |
| `BUILD_DHI_ENABLED` | `true` | Whether DHI distroless is used |

Use in downstream jobs:

```yaml
deploy:
  needs:
    - job: docker-build
      artifacts: true
  script:
    - source build.env
    - echo "Deploying $IMAGE_TAG"
```
