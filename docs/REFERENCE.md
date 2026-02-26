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
