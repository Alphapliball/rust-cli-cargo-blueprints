---
name: ci-cd
description: "Read-only CI/CD workflow architecture and local static auditing (`actionlint` and schema inspection) covering keyless OIDC claims, immutable digest-pinned artifacts, reproducible builds, SPDX SBOM fields, and SLSA provenance. Includes bundled read-only workspace baseline inspector (`node .agents/skills/ci-cd/scripts/check-ci-cd.mjs --json`)."
license: MIT
metadata:
  category: "CI/CD Automation"
  version: "2.4.5"
---

# CI/CD

Read-only CI/CD workflow architecture and local static auditing (`actionlint` and schema inspection) covering keyless OIDC claims, immutable digest-pinned artifacts, reproducible builds, SPDX SBOM fields, and SLSA provenance.

## Mandatory Step 1 — Run Workspace Baseline Inspector First

**CRITICAL PREREQUISITE:** Before generating, reviewing, or modifying any code with this skill, you MUST execute the bundled read-only diagnostic script (`scripts/check-ci-cd.mjs --json`) via your Shell/Bash tool to load the live workspace AST, compiler, and dependency baseline JSON:

```console
node .agents/skills/ci-cd/scripts/check-ci-cd.mjs --json
```

1. **Mandatory Baseline Scan (Do Not Skip)**: Run `node .agents/skills/ci-cd/scripts/check-ci-cd.mjs --json` from the workspace root first (or if installed globally/per-agent under `~/.agents/skills/ci-cd`, `~/.claude/skills/ci-cd`, `.cursor/skills/ci-cd/scripts/check-ci-cd.mjs`, or `.claude/skills/ci-cd/scripts/check-ci-cd.mjs`, execute `node "<skill-folder-path>/scripts/check-ci-cd.mjs" --json` relative to this `SKILL.md` file) and parse `detectedPackages`, `configsFound`, `gates`, and `recommendations` before proposing changes.
2. **Apply Architecture Rules**: Implement composable changes aligned with the JSON baseline report and the reference patterns below.
3. **Post-Edit Verification**: Run `node .agents/skills/ci-cd/scripts/check-ci-cd.mjs --strict` to verify all baseline gates pass before finalizing.

## When to Use

Apply this skill when working on tasks involving:

- Auditing workflow YAML locally with `actionlint` to confirm short-lived OIDC workload identity replaces static cloud keys
- Inspecting immutable OCI container and release tarball workflow schemas for SPDX SBOM and SLSA provenance fields
- Reviewing deterministic CI cache key schemas to verify untrusted PR keys stay isolated from release build caches
- Statically validating environment-gated promotion workflow definitions and cryptographic artifact digest references

## Architecture & Implementation Rules

### 1. Static Audit of Keyless OIDC Permissions & Supply-Chain Attestations
- Audit workflow specifications locally with `actionlint` and read-only schema inspection to confirm release jobs declare short-lived OIDC tokens (`id-token: write`) scoped to repository, branch/tag, and Environment claims rather than static cloud keys.
- Verify via static workflow inspection that release specs include SPDX Software Bill of Materials (SBOM) generation and signed SLSA build provenance attestation (`actions/attest-build-provenance`) keyed to an immutable SHA-256 digest.
- Inspect cache key schemas locally to confirm pull requests from unprivileged branches read baseline caches without poisoning release build caches.

### 2. Static Lockfile Hygiene, Schema Validation & Concurrency Inspection
- Inspect workflow step schemas locally to verify dependency installs use frozen lockfile flags (`npm ci`, `uv sync --frozen`, `go build -mod=readonly`, `cargo build --locked`) rather than unpinned package resolution.
- Audit release workflow schemas to confirm `concurrency: { cancel-in-progress: false }` is declared so overlapping release tags queue cleanly instead of aborting an in-flight job.
- Inspect OCI metadata step schemas to verify deterministic labels (`org.opencontainers.image.revision`, `org.opencontainers.image.source`, `org.opencontainers.image.created`) and an explicit `@sha256:` digest output.

### 3. Reference Pattern (`docs/ci-schemas/oidc-container-release-audit.yml`)

```yaml
# Read-only reference workflow schema for local `actionlint` and static YAML audit
name: OIDC Immutable Container Release

on:
  push:
    tags:
      - 'v[0-9]+.[0-9]+.[0-9]+'

permissions: {}

concurrency:
  group: oci-release-${{ github.ref }}
  cancel-in-progress: false

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}/ledger-api

jobs:
  build-attest-publish:
    name: Build, SBOM, and Attest OCI Artifact
    runs-on: ubuntu-24.04
    environment: release-registry
    timeout-minutes: 25
    permissions:
      contents: read
      packages: write
      id-token: write
      attestations: write
    outputs:
      image_digest: ${{ steps.build.outputs.digest }}
    steps:
      - name: Checkout tagged release commit
        uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
        with:
          persist-credentials: false

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@b5ca514318bd6ebac0fb2aedd5d36ec1b5c232a2 # v3.10.0

      - name: Authenticate to container registry via short-lived token
        uses: docker/login-action@74a5d142397b4f367a81961eba4e8cd7edddf772 # v3.4.0
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract immutable OCI metadata
        id: meta
        uses: docker/metadata-action@902fa8ec7d6ecbf8d84d53849b23e1840041c006 # v5.7.0
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=semver,pattern={{version}}
            type=sha,prefix=sha-

      - name: Build image with SPDX SBOM (dry-run schema example)
        id: build
        uses: docker/build-push-action@471d1dc4e07e5cdedd4c2171150001c434f0b7a4 # v6.15.0
        with:
          context: .
          file: deploy/Dockerfile.api
          push: false
          sbom: true
          provenance: mode=max
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha,scope=release-api
          cache-to: type=gha,mode=max,scope=release-api

      - name: Generate SLSA build provenance attestation
        uses: actions/attest-build-provenance@c074443f1aee8d4aeeae555aebba3282517141b2 # v2.2.3
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          subject-digest: ${{ steps.build.outputs.digest }}
          push-to-registry: false
```

## CI/CD Workspace & Architecture Baseline Check (Baseline CLI)

When implementing, refactoring, or auditing CI/CD modules, run the bundled zero-dependency, read-only workspace inspector (`node:fs`/`node:path` only, no `npm install` required) first to inspect `docs/ci-schemas/oidc-container-release-audit.yml`, `package.json`, target `*.yml, *.yaml` files, and CI/CD architectural gates (`nonCancelingReleaseConcurrencyAndProtectedEnv`, `buildxSbomAndMaxProvenance`, `digestBoundProvenanceAttestation`, `noStaticLongLivedCloudKeysInReleaseHygiene`) in one pass instead of manual file-by-file probing:

```console
node .agents/skills/ci-cd/scripts/check-ci-cd.mjs --json
```

*(If this skill was loaded from `.cursor/skills/ci-cd`, `.claude/skills/ci-cd`, `.windsurf/skills/ci-cd`, or `skills/ci-cd`, replace `.agents/skills/ci-cd` with that skill directory path when running from the workspace root.)*

| Flag | Description |
| :--- | :--- |
| `--json` | Emit structured JSON workspace diagnostics with exit code `0` (`oidcContainerReleaseWorkflowReady`, `targetFilesFound`, `nonCancelingReleaseConcurrencyAndProtectedEnv`, `buildxSbomAndMaxProvenance`, `digestBoundProvenanceAttestation`, `noStaticLongLivedCloudKeysInReleaseHygiene`, `strictPassed`, `recommendations`) |
| `--strict` | Exit with code 1 if `oidcContainerReleaseWorkflowReady`, `targetFilesFound`, `nonCancelingReleaseConcurrencyAndProtectedEnv`, `buildxSbomAndMaxProvenance`, `digestBoundProvenanceAttestation`, or `noStaticLongLivedCloudKeysInReleaseHygiene` fail (supported alone or combined with `--json` / `--schema`) |
| `--schema` | Print resolved CI/CD manifest inventory, matched files per gate, and anti-pattern diagnostics |
| `--cwd <dir>` | Inspect a target workspace directory instead of the current working directory |

## Implementation Workflow

1. **Baseline Workspace Scan**: Run `node .agents/skills/ci-cd/scripts/check-ci-cd.mjs --json` from the workspace root first to capture active manifests, target file inventory, and baseline gate status in one read-only pass. Run read-only local static workflow auditing (`actionlint` and YAML schema inspection) on existing workflow specifications without modifying live CI pipelines.
2. Implement composable changes following `references/architecture-rules.md`.
3. Add or update deterministic tests covering nominal paths, boundary conditions, and failure states.
4. **Post-Edit Verification**: Run `node .agents/skills/ci-cd/scripts/check-ci-cd.mjs --strict` to verify workspace baseline invariants and walk through `references/verification-checklist.md` before finalizing.

## Additional References

- [Architecture Rules](./references/architecture-rules.md)
- [Verification Checklist](./references/verification-checklist.md)
