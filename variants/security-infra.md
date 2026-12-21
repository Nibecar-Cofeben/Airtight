# Variant: Security & infrastructure

For Terraform/IaC, Dockerfiles, CI/CD pipelines, IAM policies, Cloud/Firestore security rules, and defensive audits. Initialise with `--variant security-infra --require-run`.

## Role mapping

| Role | Does |
| :--- | :--- |
| `architect` | `spec.md`: target topology, trust boundaries, least-privilege matrix, rollback plan. `criteria.md`: concrete security invariants (no public buckets, explicit deny-by-default, zero wildcard IAM, reproducible plan). |
| `scout` | Fetches vendor security advisories, provider schemas, CVE notes, or compliance baselines from outside `./` into `assets/refs/`; user confirms before use. |
| `maker` | Writes IaC modules, Dockerfiles, CI workflows, or security rules inside `./`. Never applies changes or runs scanners. |
| `specialist` | Threat-modeling & red-team layer: writes negative/abuse test cases (privilege escalation, unauthenticated access, cross-tenant reads, injection paths) against the spec. |
| `runner` | Executes dry-runs, validators, static scanners, and rule emulators (`terraform validate/plan`, `hadolint`, `trivy`, rule test suites) via `airtight run`. Never runs destructive apply without explicit user approval. |
| `goldfish` | Audits configs, threat tests, and `runner` plan/scan output against `criteria.md`. Specifically looks for overly broad permissions, secret exposure, missing validation, and drift between plan and spec. |
| `enforcer` | Sanctions hardcoded credentials, unlogged apply/deploy commands, skipped red-team checks, or leftover `.tfstate`/secret temp files. |
| `wildcard` | Port matrices, IAM role summary tables, or runbook checklists inside `./`. |

## Bans (STRIKE & REJECT)

- **Zero secrets in code or logs:** Hardcoded keys, tokens, passwords, or private certs trigger immediate `STRIKE & REJECT`.
- **No wildcard permissions (`*` on action + resource)** unless explicitly justified and approved in `spec.md`.
- **No live deploy/apply by any agent** without explicit user confirmation recorded in the ledger.
- **No suppressing scanner warnings** (`# nosec`, `ignore`) without an explicit waiver in `criteria.md`.

## Gates specific to security & infra

1. **Dry-run & scan gate:** `runner` passes validation, static security scan, and negative/abuse tests with exit `0`.
2. **Adversarial goldfish pass:** Fresh `goldfish` reviews both the config and the dry-run plan for unintended blast radius before anything is applied.
