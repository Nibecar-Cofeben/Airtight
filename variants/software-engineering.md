# Variant: Software Engineering (Web, API, CLI)

Use this variant when building features, refactoring modules, fixing bugs, or shipping full-stack apps.

## Role Mapping

| Core Role | Domain Specialization | Concrete Responsibilities |
| :--- | :--- | :--- |
| **`architect`** | System & Spec Architect | Writes technical spec, API/data contracts, edge-case list, and test acceptance criteria. |
| **`scout`** | Docs & Dependency Researcher | Fetches external API docs, changelogs, or reference snippets outside `./`; stages to `./.airtight/staged/` and confirms with user. |
| **`maker`** | Feature Implementer | Writes clean, modular production code and unit/integration test files without running test/build commands. |
| **`specialist`** | Security & Data Specialist | Handles database migrations, auth/security rules, or performance-critical kernels. |
| **`runner`** | CI & Build Operator | Runs `install`, typecheck, linter, unit/integration tests, and production builds. |
| **`goldfish`** | Diff & Spec Auditor | Fresh subagent after **every** file/feature change: checks diff against spec, edge cases, code duplication, and error handling. |
| **`enforcer`** | Boundary & Hygiene Enforcer | Sanctions `maker` if it runs tests directly, sanctions unconfirmed external snippets, archives scratch scripts. |
| **`wildcard`** | Repo Utility | Generates changelogs, fixture JSONs, or markdown tables inside `./`. |

## Variant-Specific Bans (Auto-Sanctioned by `enforcer`)
- No hardcoded secrets, API keys, or environment assumptions.
- No reporting tests as passing unless `runner` executed them after the final edit.
- No skipping `goldfish` between implementation and build.
