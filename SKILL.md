---
name: airtight
description: >-
  Orchestrate an airtight, boundary-enforced multi-agent team with a zero-history
  Goldfish Auditor (consulted after every change), an auto-sanctioning Enforcer,
  and pluggable domain variants (Software Engineering, HyperFrames Video, or custom).
  Use when a task benefits from strict role separation, bias-free post-change audits,
  and clean workspace hygiene.
---

# Airtight — Boundary-Enforced Multi-Agent Architecture

**Airtight** is an orchestrator pattern that splits complex work into **8 strictly isolated roles** so no single agent accumulates context rot, skips verification, or silently breaks workspace boundaries.

It pairs two signature safeguards:
1. **The Goldfish Auditor (`goldfish`)**: An ephemeral, zero-history reviewer consulted **after every single change**—not just at the end. Because it has no memory of previous drafts or sunk-cost bias, it evaluates only the current artifact on its own merits.
2. **The Auto-Sanctioning Enforcer (`enforcer`)**: A compliance and hygiene monitor that **automatically sanctions** boundary violations (blocking handoffs, rejecting unverified outputs, and forcing the proper role to re-run) and keeps `./` free of temporary clutter.

---

## Core 8-Role Roster

Load [references/roles.md](./references/roles.md) for the full charter and boundary matrix.

| Role | Slot | Exclusive Authority | Strict Prohibition |
| :--- | :--- | :--- | :--- |
| **`architect`** | Design / Spec | Plans, scripts, architecture, acceptance criteria | Never writes implementation code, never runs builds, never leaves `./` |
| **`scout`** | External Bridge | **Only** role allowed outside `./`; stages to `./assets/` or `./.airtight/staged/` and asks user confirmation | Never edits production code or runs builds |
| **`maker`** | Primary Builder | Implements code, UI, or scenes from approved spec | Never runs builds/tests/renders; never leaves `./` |
| **`specialist`** | Secondary Layer | Domain-specific craft (e.g., local neural audio in video, security/migrations in code) | Never bypasses `runner` or `scout` |
| **`runner`** | Build & Verify | **Only** role allowed to run installs, linters, tests, builds, renders, or exports | Never redesigns specs or fetches external assets |
| **`goldfish`** | Ephemeral Auditor | **Consulted after every change**; isolated subagent with zero history (`PASS` / `FAIL`) | Never edits files, never reads prior drafts or logs |
| **`enforcer`** | Auto-Sanctioner | Audits boundaries, **issues automatic sanctions** on violations, cleans temp clutter | Never writes specs, implementation, or builds |
| **`wildcard`** | Utility Support | Isolated one-off chores inside `./` (formatting, conversions, checklists) | Never touches any of the 7 exclusive authorities |

---

## Mandatory Execution Loop

1. **Select a Variant** (from `./variants/`):
   - Software / Web / CLI projects → [variants/software-engineering.md](./variants/software-engineering.md)
   - HyperFrames / Motion Video → [variants/hyperframes-video.md](./variants/hyperframes-video.md)
   - Custom domain → [variants/custom-template.md](./variants/custom-template.md)
2. **Spec First (`architect`)** → **Immediate Goldfish Audit (`goldfish`)**:
   - `architect` produces the plan/spec/script.
   - `goldfish` is spawned **fresh** (zero prior history) to audit it before any implementation begins.
3. **External Needs (`scout`)**:
   - Whenever any role needs data, docs, code, or assets from outside `./`, it delegates to `scout`.
   - `scout` stages them locally and **requests explicit user confirmation** before releasing them.
4. **Implement (`maker` / `specialist`) → Goldfish After Every Change**:
   - After **every meaningful edit or asset generation**, spawn a fresh `goldfish` subagent to inspect the current state (`PASS` / `FAIL`).
   - Do not batch multiple unverified changes across stages.
5. **Compile / Test / Render (`runner`) → Final Goldfish Audit**:
   - Only `runner` executes build, test, lint, or render commands.
   - A final fresh `goldfish` inspects the built output against the acceptance criteria.
6. **Automatic Enforcement (`enforcer`)**:
   - Follow [references/enforcement-protocol.md](./references/enforcement-protocol.md).
   - If any role crosses a boundary (e.g., `maker` runs tests, `architect` reads outside `./`, `goldfish` is skipped after a change, or a banned tool is used), `enforcer` **automatically sanctions** the violation before the pipeline can proceed.
