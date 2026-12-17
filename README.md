# Airtight

**One installable skill for boundary-enforced multi-agent execution, zero-history Goldfish audits after every change, and automatic sanctions.**

Most multi-agent setups fail in two predictable ways:
1. **Context rot & sunk-cost bias** — the same agent that wrote a draft reviews it and convinces itself it's "good enough."
2. **Boundary drift** — builders run half-baked tests, planners silently fetch unverified external files, and temporary clutter piles up in the workspace.

**Airtight** solves both with an **8-role separation of powers**, a **Goldfish Auditor** consulted after every single change, an **Auto-Sanctioning Enforcer**, and **pluggable domain variants** so the architecture works across software engineering, video production, or your own custom workflows.

---

## Install

Install directly as a single skill via [`skills`](https://github.com/vercel-labs/skills):

```bash
npx skills add <your-github-username>/airtight
```

Or copy this directory into `.agents/skills/airtight/` (project-level) or `~/.agents/skills/airtight/` (global).

---

## Architecture

```text
User Request
   │
   ▼
[1. architect] ──► [goldfish (fresh)] ──► PASS
   │                                       │
   ├─► (needs external data/assets?) ──► [2. scout] ──► User Confirmation ──► ./assets/
   │
   ▼
[3. maker] + [4. specialist] ──► [goldfish (fresh after EVERY change)] ──► PASS
   │
   ▼
[5. runner] (exclusive build/test/render) ──► [goldfish (fresh)] ──► PASS ──► Final Deliverable

   ▲
   │  Continuous monitoring & automatic sanctions on any boundary breach
[7. enforcer] ◄──► [8. wildcard] (isolated utility chores)
```

---

## The 8 Roles

| Role | Name | Exclusive Authority |
| :--- | :--- | :--- |
| **Architect** | `architect` | Specs, scripts, architecture, acceptance criteria |
| **Scout** | `scout` | **Only** role allowed outside `./`; stages locally & requires user confirmation |
| **Maker** | `maker` | Primary implementation (code, UI, scenes) |
| **Specialist** | `specialist` | Domain-specific secondary layer (e.g., neural audio, migrations/security) |
| **Runner** | `runner` | **Only** role allowed to run installs, linters, tests, builds, or renders |
| **Goldfish** | `goldfish` | **Zero-history auditor** spawned fresh **after every change** (`PASS` / `FAIL`) |
| **Enforcer** | `enforcer` | **Automatic sanctions** on rule breaches + workspace hygiene |
| **Wildcard** | `wildcard` | One-off utility chores inside `./` without polluting core roles |

---

## Key Mechanics

### 1. The Goldfish Rule (`goldfish`)
Inspired by ephemeral zero-context review patterns: **`goldfish` has no memory**. Every time `architect`, `maker`, `specialist`, or `runner` completes a change, a brand-new isolated `goldfish` instance inspects **only the current artifact and acceptance criteria**. No conversation history, no prior excuses.

### 2. Automatic Sanctions (`enforcer`)
The `enforcer` doesn't just suggest improvements—it **automatically blocks and remediates** violations:
- **Outside `./` without `scout`?** → Quarantine & discard fetched data; force `scout` + user confirmation.
- **Build/test/render run by `maker` instead of `runner`?** → Invalidate result; force `runner` re-run.
- **Skipped `goldfish` after a change?** → Halt pipeline until a fresh audit runs.
- **Banned tool/pattern used (e.g., robotic TTS in video)?** → Strike & reject artifact; force regeneration.

---

## Extensible Variants

Airtight is domain-agnostic out of the box and ships with pluggable variants in [`variants/`](./variants/):

- **[Software Engineering](./variants/software-engineering.md)** — Web apps, APIs, CLIs, refactoring, and test-gated shipping.
- **[HyperFrames Video](./variants/hyperframes-video.md)** — Programmatic `HTML + CSS + GSAP` video with Hook-First gates, local neural TTS (`loudnorm`), and FFmpeg verification.
- **[Custom Template](./variants/custom-template.md)** — Drop in your own `variants/<domain>.md` to adapt the 8 roles and bans to any field.

---

## Repository Layout

```text
airtight/
├── SKILL.md                          # Single installable entry-point skill
├── README.md                         # Overview, install, and architecture
├── references/
│   ├── roles.md                      # 8-role charter & boundary matrix
│   └── enforcement-protocol.md       # Goldfish cadence & automatic sanctions
└── variants/
    ├── software-engineering.md       # Dev / engineering variant
    ├── hyperframes-video.md          # HyperFrames + FFmpeg video variant
    └── custom-template.md            # Template for new domain variants
```

---

## License

MIT
