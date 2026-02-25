# Getting Started

This guide walks you through setting up the Docker Build component for your project.

## Prerequisites

- GitLab CI/CD enabled on your repository
- Container registry access (ECR, GCR, Docker Hub, etc.)
- A Bun application with `package.json` and `bun.lock`

## Step 1: Create `.gitlab-ci.yml`

Create a `.gitlab-ci.yml` file in your repository root:

```yaml
include:
  - component: $CI_SERVER_FQDN/pvhcorp/b2b/platform-components/df-factory/template@main
    inputs:
      language: bun
      builder_image: "oven/bun:1.3.9-alpine"
      registry: registry.example.com/my-team/my-app
      registry_user: $REGISTRY_USER
      registry_password: $REGISTRY_PASS
      entrypoint: "src/index.ts"
      port: "3000"

stages:
  - build
```

## Step 2: Set CI/CD Variables

In GitLab, go to **Settings > CI/CD > Variables** and add:

| Variable | Value | Protected | Masked |
|----------|-------|-----------|--------|
| `REGISTRY_USER` | Your registry username | Yes | No |
| `REGISTRY_PASS` | Your registry password/token | Yes | Yes |

### AWS ECR Example

For AWS ECR, you can generate the token dynamically:

```yaml
stages:
  - .pre
  - build

ecr-login:
  stage: .pre
  image: amazon/aws-cli:latest
  script:
    - echo "ECR_TOKEN=$(aws ecr get-login-password --region eu-central-1)" >> ecr.env
  artifacts:
    reports:
      dotenv: ecr.env

# The docker-build job will use ECR_TOKEN automatically
```

Then update your inputs:
```yaml
inputs:
  registry_user: AWS
  registry_password: $ECR_TOKEN
```

## Step 3: Application Requirements

Your application needs:

### Required Files

```
your-app/
├── package.json      # With name, version, scripts
├── bun.lock          # Lock file (run: bun install)
└── src/
    └── index.ts      # Your entrypoint
```

### Required package.json Scripts

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "scripts": {
    "generate-docs": "echo 'No docs to generate'",
    "build": "echo 'No build step needed'"
  }
}
```

If you have actual build steps:
```json
{
  "scripts": {
    "generate-docs": "typedoc --out docs",
    "build": "bun build ./src/index.ts --outdir ./dist"
  }
}
```

### Health Endpoint

Your app should expose a `/health` endpoint:

```typescript
// src/index.ts
Bun.serve({
  port: process.env.PORT || 3000,
  fetch(req) {
    const url = new URL(req.url);

    if (url.pathname === "/health") {
      return new Response("ok");
    }

    return new Response("Hello World!");
  }
});
```

## Step 4: Run Your Pipeline

Push your changes. The pipeline will:

1. Generate an optimized Dockerfile
2. Build a multi-stage image
3. Push to your registry

### What Gets Built

| Branch | Target | Shell | Use Case |
|--------|--------|-------|----------|
| `main`, `master`, tags | `production` | No | Production deployments |
| `develop`, `feature/*`, MRs | `debug` | Yes | Development, debugging |

## Step 5: Add Integration Tests (Optional)

Add a test stage to verify your container works:

```yaml
stages:
  - build
  - test

integration-test:
  stage: test
  image: docker:27-cli
  services:
    - docker:27-dind
  needs:
    - job: docker-build
      artifacts: true
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - source build.env
    - echo "$REGISTRY_PASS" | docker login -u "$REGISTRY_USER" --password-stdin "${IMAGE_TAG%%/*}"
  script:
    - docker run -d --name test-app -p 3000:3000 "$IMAGE_TAG"
    - sleep 5
    - |
      docker run --rm --network container:test-app curlimages/curl:latest \
        -sf http://localhost:3000/health && echo "Health OK"
  after_script:
    - docker rm -f test-app 2>/dev/null || true
```

## Troubleshooting

### Build Fails: "bun.lock not found"

Run `bun install` locally to generate the lock file, then commit it.

### Build Fails: "generate-docs script not found"

Add a placeholder script to `package.json`:
```json
"scripts": {
  "generate-docs": "echo 'No docs'"
}
```

### Container Crashes: "exec format error"

Check your `builder_image` matches your target platform. Use Alpine-based images for DHI compatibility.

### Health Check Fails

Ensure your app:
1. Listens on the port specified in inputs (default: 3000)
2. Exposes a `/health` endpoint that returns 200 OK

## Next Steps

- [Configuration Reference](configuration.md) - All available inputs
- [Architecture](architecture.md) - Understand how it works
- [Adding Languages](adding-languages.md) - Extend for Node, Java, etc.
