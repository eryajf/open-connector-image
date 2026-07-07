---
title: CI/CD Workflow Specification - OpenConnector Image
version: 1.0
date_created: 2026-07-07
last_updated: 2026-07-07
owner: DevOps Team
tags: [process, cicd, github-actions, container-image, open-connector]
---

## Workflow Overview

**Purpose**: Build and publish multi-architecture OpenConnector container images when the upstream source changes.
**Trigger Events**: Weekly schedule; manual workflow dispatch.
**Target Environments**: GitHub Container Registry and CNB Docker Registry.

## Execution Flow Diagram

```mermaid
graph TD
    A[Scheduled or manual trigger] --> B[Checkout upstream source]
    B --> C[Resolve upstream commit metadata]
    C --> D[Authenticate to registries]
    D --> E{Commit tag exists in GHCR and CNB?}
    E -->|Yes, not forced| F[Skip build]
    E -->|No or forced| G[Build multi-arch image]
    G --> H[Push GHCR tags]
    G --> I[Push CNB tags]
    H --> J[Summarize result]
    I --> J
    F --> J

    style A fill:#e1f5fe
    style F fill:#e8f5e8
    style J fill:#e8f5e8
    style E fill:#f3e5f5
```

## Jobs & Dependencies

| Job Name | Purpose | Dependencies | Execution Context |
| --- | --- | --- | --- |
| build | Resolve upstream source state, skip unchanged commits, build and publish images when needed | Upstream GitHub repo; GHCR; CNB Docker Registry | Ubuntu GitHub-hosted runner with Docker Buildx |

## Requirements Matrix

### Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria |
| --- | --- | --- | --- |
| REQ-001 | Build from `oomol-lab/open-connector` without storing source in this repo | High | Workflow checks out upstream source during the run and uses this repository's maintained Dockerfile |
| REQ-002 | Run automatically once per week | High | Workflow contains a weekly schedule trigger |
| REQ-003 | Support manual runs with optional `source_ref` and `force_build` | High | Dispatch inputs are available and affect source selection/build decision |
| REQ-004 | Skip unchanged upstream commits | High | Build is skipped when both registries contain `sha-<full_commit_sha>` |
| REQ-005 | Publish to GHCR and CNB on build | High | Both registries receive identical semantic tags |
| REQ-006 | Build `linux/amd64` and `linux/arm64` images | Medium | Published image manifest includes both platforms |

### Security Requirements

| ID | Requirement | Implementation Constraint |
| --- | --- | --- |
| SEC-001 | Use least-privilege GitHub token permissions | Workflow grants `contents: read` and `packages: write` only |
| SEC-002 | Keep CNB credentials out of source control | CNB access token is read only from `CNB_TOKEN` secret |
| SEC-003 | Avoid source vendoring | Workflow uses upstream source as build context and this repository's Dockerfile as build instructions |

### Performance Requirements

| ID | Metric | Target | Measurement Method |
| --- | --- | --- | --- |
| PERF-001 | No-op run duration | Under 5 minutes | Scheduled run when commit tag already exists |
| PERF-002 | Build duration | Under 180 minutes | Workflow job timeout and Actions runtime logs |

## Input/Output Contracts

### Inputs

```yaml
workflow_dispatch:
  force_build: boolean # Default false; bypasses unchanged-commit skip
  source_ref: string   # Default main; upstream branch, tag, or commit

environment:
  SOURCE_REPOSITORY: oomol-lab/open-connector
  IMAGE_NAME: open-connector
  CNB_IMAGE: docker.cnb.cool/znb/images/open-connector
  PLATFORMS: linux/amd64,linux/arm64
```

### Outputs

```yaml
images:
  ghcr: ghcr.io/<github-owner>/open-connector
  cnb: docker.cnb.cool/znb/images/open-connector

tags:
  - latest
  - main
  - sha-<full_commit_sha>
  - <YYYYMMDD>-<short_sha>
```

### Secrets & Variables

| Type | Name | Purpose | Scope |
| --- | --- | --- | --- |
| Secret | `CNB_TOKEN` | Authenticate to CNB Docker Registry as user `cnb` | Repository |
| Secret | `GITHUB_TOKEN` | Authenticate to GHCR | GitHub-provided workflow token |

## Execution Constraints

### Runtime Constraints

- **Timeout**: 180 minutes.
- **Concurrency**: One OpenConnector image workflow run at a time.
- **Resource Limits**: GitHub-hosted Ubuntu runner with Docker Buildx and QEMU.

### Environmental Constraints

- **Runner Requirements**: Linux runner with Docker available.
- **Network Access**: GitHub, GHCR, CNB Docker Registry, and upstream package sources required by the Dockerfile.
- **Permissions**: GHCR package write access and valid CNB registry token.

## Error Handling Strategy

| Error Type | Response | Recovery Action |
| --- | --- | --- |
| Upstream checkout failure | Fail workflow | Retry after upstream or network recovery |
| Registry authentication failure | Fail before build | Fix `CNB_TOKEN` or GitHub package permissions |
| Registry tag inspection failure | Treat as missing tag | Build and push both registries |
| Docker build failure | Fail workflow | Inspect build logs, maintained Dockerfile, and upstream source changes |
| Push failure | Fail workflow | Retry after registry or credential issue is fixed |

## Quality Gates

| Gate | Criteria | Bypass Conditions |
| --- | --- | --- |
| Source identity | Commit SHA resolved before publishing | None |
| Unchanged skip | Both registry commit tags must exist | `force_build=true` |
| Multi-arch build | Build targets `linux/amd64` and `linux/arm64` | None |
| Immutable traceability | Every build publishes `sha-<full_commit_sha>` | None |

## Monitoring & Observability

### Key Metrics

- **Success Rate**: Track scheduled workflow success in GitHub Actions.
- **Execution Time**: Compare skipped runs with build runs.
- **Registry Completeness**: Confirm both registries contain each immutable SHA tag.

### Alerting

| Condition | Severity | Notification Target |
| --- | --- | --- |
| Scheduled workflow failure | Medium | Repository Actions notifications |
| Missing CNB token | High | Repository maintainers |
| Multi-arch manifest missing | Medium | Repository maintainers |

## Integration Points

| System | Integration Type | Data Exchange | SLA Requirements |
| --- | --- | --- | --- |
| `oomol-lab/open-connector` | Source repository | Git checkout by ref and Docker build context | Available during workflow run |
| GHCR | Image registry | Docker manifest and layers | Accepts `GITHUB_TOKEN` package writes |
| CNB Docker Registry | Image registry | Docker manifest and layers | Accepts `CNB_TOKEN` package writes |

## Compliance & Governance

### Audit Requirements

- **Execution Logs**: Retained according to GitHub Actions repository settings.
- **Approval Gates**: Workflow changes require normal repository review.
- **Change Control**: Update this specification when workflow behavior changes.

### Security Controls

- **Access Control**: Registry writes are limited to workflow credentials.
- **Secret Management**: CNB token is stored only as a GitHub Actions secret.
- **Vulnerability Scanning**: Out of scope for v1; consumers may scan published images.

## Edge Cases & Exceptions

| Scenario | Expected Behavior | Validation Method |
| --- | --- | --- |
| GHCR has commit tag but CNB does not | Rebuild and push both registries | Remove or miss CNB tag, run workflow |
| CNB has commit tag but GHCR does not | Rebuild and push both registries | Remove or miss GHCR tag, run workflow |
| Manual run for non-main ref | Build selected upstream ref when missing or forced | Dispatch with `source_ref` |
| Manual forced run for existing commit | Rebuild and overwrite mutable tags | Dispatch with `force_build=true` |
| Missing `CNB_TOKEN` | Authentication step fails | Run without secret in a test repo |

## Validation Criteria

### Workflow Validation

- **VLD-001**: Workflow YAML parses and exposes `schedule` and `workflow_dispatch` triggers.
- **VLD-002**: `CNB_TOKEN` is the only user-provided secret.
- **VLD-003**: Build step uses this repository's maintained Dockerfile with upstream source context.
- **VLD-004**: Both registry paths receive the same tag set.
- **VLD-005**: Skipped runs do not execute the Docker build step.

### Performance Benchmarks

- **PERF-001**: Unchanged scheduled run completes after registry inspection.
- **PERF-002**: Build run completes before the 180-minute timeout.

## Change Management

### Update Process

1. Update this specification.
2. Review workflow behavior changes.
3. Apply workflow updates.
4. Validate with a manual dispatch.
5. Confirm tags and manifests in both registries.

### Version History

| Version | Date | Changes | Author |
| --- | --- | --- | --- |
| 1.0 | 2026-07-07 | Initial workflow specification | DevOps Team |

## Related Specifications

- GitHub Actions workflow: `.github/workflows/build-open-connector-image.yml`
- CNB Docker Registry docs: <https://docs.cnb.cool/zh/artifact/docker.md>
- CNB access token docs: <https://docs.cnb.cool/zh/guide/access-token.md>
