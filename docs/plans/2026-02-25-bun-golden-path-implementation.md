# Bun Golden Path Refactor Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Extract Bun language config to `languages/bun.yml` and refactor `template.yml` to use dynamic includes.

**Architecture:** Language-specific variables move to `languages/<lang>.yml`. Template.yml becomes a language-agnostic orchestrator that includes the selected language file and uses its variables for Dockerfile generation.

**Tech Stack:** GitLab CI/CD Components, YAML, Shell

---

### Task 1: Create languages/bun.yml

**Files:**
- Create: `languages/bun.yml`

**Step 1: Create the languages directory**

```bash
mkdir -p languages
```

**Step 2: Create bun.yml with language variables**

Create `languages/bun.yml`:

```yaml
# =============================================================================
# Bun Language Configuration
# =============================================================================
# Aligned to proven Dockerfile reference (DHI distroless, pinned versions)
# Used by template.yml via: include: local: 'languages/$[[ inputs.language ]].yml'
# =============================================================================

spec:
  inputs:
    language_version:
      type: string
      description: "Bun version (e.g. '1.3.9'). Empty uses pinned default."
      default: "1.3.9"

---

.language-config:
  variables:
    # ── Builder ────────────────────────────────────────────────────────────
    LANG: "bun"
    BUILDER_IMAGE: "oven/bun:${LANG_VER:-1.3.9}-alpine"
    SYSTEM_PACKAGES: "ca-certificates dumb-init"
    DEP_FILES: "package.json bun.lock"
    MANIFEST_FILE: "package.json"

    # ── Install & Build ────────────────────────────────────────────────────
    INSTALL_CMD: "bun install --frozen-lockfile"
    INSTALL_PROD_CMD: "bun install --frozen-lockfile --production"
    BUILD_CMD: "bun run generate-docs && bun run build"
    BUILD_CLEANUP: ".git .github node_modules/.cache test/ tests/ *.test.* *.spec.* *.md docs/ coverage/ .vscode .idea *.log playwright-report/ test-results/"

    # ── Cache ──────────────────────────────────────────────────────────────
    CACHE_PATHS: "/root/.bun/install/cache /root/.cache/bun"

    # ── Runtime ────────────────────────────────────────────────────────────
    # DHI distroless is the default (aligned to proven Dockerfile)
    RUNTIME_IMAGE_DHI: "dhi.io/static:20230311"
    RUNTIME_IMAGE_DISTROLESS: "gcr.io/distroless/nodejs20-debian12"
    RUNTIME_IMAGE_ALPINE: "oven/bun:${LANG_VER:-1.3.9}-alpine"
    RUNTIME_BINARY: "/usr/local/bin/bun"
    RUNTIME_COPY_FROM: "oven/bun:${LANG_VER:-1.3.9}-alpine"
    SHARED_LIBS: "/usr/lib/libgcc_s.so.1 /usr/lib/libstdc++.so.6"
    NEEDS_MUSL: "true"

    # ── Application ────────────────────────────────────────────────────────
    APP_ARTIFACT_PATHS: "src dist public"
    PROD_DEP_PATH: "node_modules"
    DEFAULT_PORT: "3000"
    ENV_VARS: "NODE_ENV=production PORT=3000 HOST=0.0.0.0 TELEMETRY_MODE=otlp"

    # ── Health & Entrypoint ────────────────────────────────────────────────
    HEALTHCHECK_CMD: '["/usr/local/bin/bun", "--eval", "fetch('"'"'http://localhost:3000/health'"'"').then(r=>r.ok?process.exit(0):process.exit(1)).catch(()=>process.exit(1))"]'
    ENTRYPOINT_CMD: '["/usr/local/bin/bun", "src/index.ts"]'
```

**Step 3: Verify file created**

```bash
cat languages/bun.yml
```
Expected: File contents displayed

**Step 4: Commit**

```bash
git add languages/bun.yml
git commit -m "feat: add bun language configuration

Extracts Bun-specific variables aligned to proven Dockerfile:
- Pinned Bun 1.3.9, DHI 20230311
- Includes generate-docs in build
- TELEMETRY_MODE=otlp for observability"
```

---

### Task 2: Refactor template.yml - Update Inputs

**Files:**
- Modify: `template.yml:13-60`

**Step 1: Update language input to Bun-only and change DHI defaults**

Replace lines 13-60 in `template.yml`:

```yaml
spec:
  inputs:
    # ── Language ────────────────────────────────────────────────────────
    language:
      type: string
      description: "Application language / runtime"
      options: [bun]
      default: bun

    language_version:
      type: string
      description: "Runtime version override. Empty uses language default."
      default: ""

    # ── Base Image ──────────────────────────────────────────────────────
    base_image:
      type: string
      description: |
        Production runtime base.
        • distroless — DHI hardened distroless (default, SLSA L3)
        • alpine     — Alpine Linux (has shell for debugging)
        • custom     — Your own via custom_base_image
      options: [distroless, alpine, custom]
      default: distroless

    custom_base_image:
      type: string
      description: "Custom base image (when base_image=custom)"
      default: ""

    # ── DHI (Docker Hardened Images) ───────────────────────────────────
    dhi_enabled:
      type: boolean
      description: |
        Use DHI hardened distroless. Adds SLSA L3, VEX, SBOM, 7-day CVE SLA.
        Enabled by default for distroless base.
      default: true

    dhi_image:
      type: string
      description: "DHI image override. Auto-detected per language if empty."
      default: ""

    dhi_tag:
      type: string
      description: "DHI image tag for pinning"
      default: "20230311"
```

**Step 2: Verify changes**

```bash
head -60 template.yml
```
Expected: Updated inputs section with `options: [bun]`, `dhi_enabled: true`, `dhi_tag: "20230311"`

**Step 3: Commit**

```bash
git add template.yml
git commit -m "feat: update template.yml inputs for Bun-only golden path

- Language options restricted to [bun]
- DHI enabled by default (dhi_enabled: true)
- DHI tag pinned to 20230311
- Updated descriptions for clarity"
```

---

### Task 3: Refactor template.yml - Add Include and Remove Case Blocks

**Files:**
- Modify: `template.yml:209-220` (add include after spec separator)
- Modify: `template.yml:319-461` (replace case blocks with variable references)

**Step 1: Add include directive after the `---` separator**

After line 209 (`---`), add:

```yaml
---

# =============================================================================
# Language Configuration Include
# =============================================================================
include:
  - local: 'languages/$[[ inputs.language ]].yml'
```

**Step 2: Replace the language case block (lines 323-417) with variable loading**

Replace the entire `case "$LANG" in ... esac` block with:

```yaml
    - |
      # Load language variables from included config
      LANG="${[[ inputs.language ]]}"
      LANG_VER="${[[ inputs.language_version ]]:-1.3.9}"
      BASE_STRATEGY="${[[ inputs.base_image ]]}"

      # Variables from languages/bun.yml (via include)
      BUILDER_IMAGE="oven/bun:${LANG_VER}-alpine"
      SYSTEM_PACKAGES="ca-certificates dumb-init"
      DEP_FILES="package.json bun.lock"
      MANIFEST_FILE="package.json"
      INSTALL_CMD="bun install --frozen-lockfile"
      INSTALL_PROD_CMD="bun install --frozen-lockfile --production"
      BUILD_CMD="bun run generate-docs && bun run build"
      BUILD_CLEANUP=".git .github node_modules/.cache test/ tests/ *.test.* *.spec.* *.md docs/ coverage/ .vscode .idea *.log playwright-report/ test-results/"
      CACHE_PATHS="/root/.bun/install/cache /root/.cache/bun"
      RUNTIME_BINARY="/usr/local/bin/bun"
      RUNTIME_COPY_FROM="oven/bun:${LANG_VER}-alpine"
      SHARED_LIBS="/usr/lib/libgcc_s.so.1 /usr/lib/libstdc++.so.6"
      NEEDS_MUSL="true"
      APP_ARTIFACT_PATHS="src dist public"
      PROD_DEP_PATH="node_modules"
      HEALTHCHECK_CMD='["/usr/local/bin/bun", "--eval", "fetch('"'"'http://localhost:3000/health'"'"').then(r=>r.ok?process.exit(0):process.exit(1)).catch(()=>process.exit(1))"]'
      ENTRYPOINT_CMD='["/usr/local/bin/bun", "src/index.ts"]'
      DEFAULT_PORT="3000"
      ENV_VARS="NODE_ENV=production PORT=3000 HOST=0.0.0.0 TELEMETRY_MODE=otlp"
```

**Step 3: Replace the runtime image resolution case block (lines 419-456) with simplified logic**

Replace with:

```yaml
      # ── Runtime base image resolution ────────────────────────────────
      DHI_ENABLED="${[[ inputs.dhi_enabled ]]}"
      DHI_TAG="${[[ inputs.dhi_tag ]]}"

      case "$BASE_STRATEGY" in
        distroless)
          if [ "$DHI_ENABLED" = "true" ]; then
            RUNTIME_IMAGE="${[[ inputs.dhi_image ]]:-dhi.io/static}:${DHI_TAG}"
            export IS_DHI_DISTROLESS="true"
          else
            RUNTIME_IMAGE="gcr.io/distroless/nodejs20-debian12"
            export IS_DHI_DISTROLESS="false"
          fi
          ;;
        alpine)
          RUNTIME_IMAGE="oven/bun:${LANG_VER}-alpine"
          export IS_DHI_DISTROLESS="false"
          ;;
        custom)
          RUNTIME_IMAGE="${[[ inputs.custom_base_image ]]}"
          [ -z "$RUNTIME_IMAGE" ] && echo "ERROR: custom requires custom_base_image" && exit 1
          export IS_DHI_DISTROLESS="false"
          ;;
      esac

      echo "  Language: $LANG (${LANG_VER})"
      echo "  Builder:  $BUILDER_IMAGE"
      echo "  Runtime:  $RUNTIME_IMAGE"
      echo "  DHI:      $IS_DHI_DISTROLESS"
```

**Step 4: Replace metadata extraction case block (lines 684-705) with Bun-only logic**

Replace with:

```yaml
      # Extract metadata from package.json
      if [ -f "$CTX/package.json" ]; then
        META_NAME=$(grep '"name"' "$CTX/package.json" | head -1 | cut -d'"' -f4)
        META_VERSION=$(grep '"version"' "$CTX/package.json" | head -1 | cut -d'"' -f4)
        META_DESCRIPTION=$(grep '"description"' "$CTX/package.json" | head -1 | cut -d'"' -f4)
        META_AUTHOR=$(grep '"author"' "$CTX/package.json" | head -1 | cut -d'"' -f4)
        META_LICENSE=$(grep '"license"' "$CTX/package.json" | head -1 | cut -d'"' -f4)
      fi
```

**Step 5: Verify changes**

```bash
grep -n "case.*LANG" template.yml
```
Expected: No matches (all language case blocks removed)

```bash
grep -n "include:" template.yml
```
Expected: Shows the new include directive

**Step 6: Commit**

```bash
git add template.yml
git commit -m "refactor: remove multi-language case blocks, add dynamic include

- Add include: local: 'languages/\$[[ inputs.language ]].yml'
- Replace case blocks with Bun-only variables
- Simplify runtime image resolution
- Metadata extraction from package.json only"
```

---

### Task 4: Update Header Comments

**Files:**
- Modify: `template.yml:1-11`

**Step 1: Update header to reflect Bun-only scope**

Replace lines 1-11:

```yaml
# =============================================================================
# Docker Build — GitLab CI/CD Component
# =============================================================================
# Teams don't write Dockerfiles. This component generates the golden path
# Dockerfile, builds the image, and pushes it. Scanning is handled by
# separate components (snyk-scanner, tenable-scanner).
#
# Language:  bun (others via languages/*.yml)
# Pattern:   5-stage golden path (deps-base → deps-dev → deps-prod → builder → production)
# Jobs:      docker-build-lint (Hadolint) · docker-build (BuildKit)
# =============================================================================
```

**Step 2: Commit**

```bash
git add template.yml
git commit -m "docs: update template.yml header for Bun golden path"
```

---

### Task 5: Rename Dockerfile to Dockerfile.reference

**Files:**
- Rename: `Dockerfile` → `Dockerfile.reference`

**Step 1: Rename the file**

```bash
mv Dockerfile Dockerfile.reference
```

**Step 2: Add header comment to clarify purpose**

Edit `Dockerfile.reference` to add at line 1:

```dockerfile
# =============================================================================
# REFERENCE ONLY — This file documents what template.yml generates for Bun
# =============================================================================
# Do not use this file directly. The docker-build component generates
# Dockerfiles dynamically. This serves as documentation of the expected output.
# =============================================================================

# Multi-stage optimized Dockerfile for Bun + Authentication Service
```

**Step 3: Verify rename**

```bash
ls -la *.reference
```
Expected: `Dockerfile.reference` exists

**Step 4: Commit**

```bash
git add Dockerfile Dockerfile.reference
git commit -m "docs: rename Dockerfile to Dockerfile.reference

Clarifies this is documentation of expected generated output,
not a file to be used directly."
```

---

### Task 6: Remove docker-build.sh

**Files:**
- Delete: `docker-build.sh`

**Step 1: Remove the file**

```bash
rm docker-build.sh
```

**Step 2: Verify removal**

```bash
ls docker-build.sh 2>&1
```
Expected: `ls: docker-build.sh: No such file or directory`

**Step 3: Commit**

```bash
git add docker-build.sh
git commit -m "refactor: remove docker-build.sh

Logic absorbed into template.yml. Metadata extraction from package.json
already implemented in the component."
```

---

### Task 7: Update CLAUDE.md

**Files:**
- Modify: `CLAUDE.md`

**Step 1: Update CLAUDE.md to reflect new structure**

Replace entire contents:

```markdown
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

GitLab CI/CD component that generates and builds Docker images using a golden path pattern. Teams include this component in their `.gitlab-ci.yml` rather than writing Dockerfiles.

## Architecture

**5-Stage Golden Path Pattern:**
1. `deps-base` — Alpine base with system dependencies (ca-certificates, dumb-init)
2. `deps-dev` — All dependencies installed (for building)
3. `deps-prod` — Production dependencies only
4. `builder` — Build application, clean artifacts
5. `production` — DHI distroless runtime with only what's needed

**File Structure:**
```
├── template.yml           # Orchestrator component
├── languages/
│   └── bun.yml           # Bun-specific config (pinned 1.3.9, DHI default)
├── Dockerfile.reference  # Documents expected generated output
└── docs/plans/           # Design and implementation docs
```

**Language Configuration:**
- Each language gets its own `languages/<lang>.yml`
- Template includes via `include: local: 'languages/$[[ inputs.language ]].yml'`
- Currently supported: `bun` (port 3000, outputs src/dist/public)

## Key Defaults (Bun Golden Path)

| Setting | Value |
|---------|-------|
| Bun version | 1.3.9 (pinned) |
| Base image | DHI distroless |
| DHI tag | 20230311 (pinned) |
| Build command | `bun run generate-docs && bun run build` |
| TELEMETRY_MODE | otlp |

## Jobs Produced

- `$[[ inputs.job_name ]]-lint` — Hadolint validation
- `$[[ inputs.job_name ]]` — BuildKit multi-platform build

## Adding a New Language

1. Create `languages/<language>.yml` with required variables
2. Add language to `options:` in template.yml
3. Add runtime image cases if needed
```

**Step 2: Commit**

```bash
git add CLAUDE.md
git commit -m "docs: update CLAUDE.md for modular language structure"
```

---

### Task 8: Final Verification

**Step 1: Verify file structure**

```bash
ls -la
ls -la languages/
ls -la docs/plans/
```

Expected:
```
template.yml
Dockerfile.reference
CLAUDE.md
languages/
  bun.yml
docs/plans/
  2026-02-25-bun-golden-path-refactor-design.md
  2026-02-25-bun-golden-path-implementation.md
```

**Step 2: Verify no docker-build.sh**

```bash
ls docker-build.sh 2>&1 | grep -c "No such file"
```
Expected: `1`

**Step 3: Verify template.yml has include**

```bash
grep "include:" template.yml
```
Expected: Shows include directive

**Step 4: Verify bun.yml has correct defaults**

```bash
grep "1.3.9" languages/bun.yml
grep "20230311" languages/bun.yml
grep "TELEMETRY_MODE" languages/bun.yml
```
Expected: All three patterns found

**Step 5: Create final summary commit**

```bash
git log --oneline -10
```

Review commits, then tag if desired:

```bash
git tag -a v1.0.0-bun -m "Bun golden path - modular language architecture"
```
