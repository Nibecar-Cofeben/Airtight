# Goldfish Audit & Automatic Enforcement Protocol

## 1. The Goldfish Rule (`goldfish`)

Named after the *Goldfish* pattern: **no memory, no sunk-cost bias, no excuses**.

- **When to invoke:** **After every single meaningful change** — after `architect` writes a spec, after `maker` or `specialist` finishes or edits a unit of work, and after `runner` produces a build or render.
- **Isolation guarantee:**
  - Never reuse an old `goldfish` conversation for a new revision.
  - Never pass git history, previous review comments, or "we tried X earlier" narratives.
  - Pass **only**:
    1. The exact current artifact (or diff + target files / rendered media).
    2. The acceptance criteria from `architect` (and active variant rules).
- **Required Output Format:**
  - Verdict: `PASS` or `FAIL`
  - Findings (if `FAIL`): `[Location / Timestamp / File:Line]` → `[Exact defect]` → `[Concrete fix]` → `[Owner role]`

---

## 2. Automatic Sanctions (`enforcer`)

The `enforcer` does not merely warn—it **automatically sanctions** any breach of the Airtight contract:

| Violation | Automatic Sanction |
| :--- | :--- |
| **Unauthorized External Access**: Any role other than `scout` reads, copies, or fetches from outside `./` | **BLOCK & QUARANTINE** — Reject the fetched data/asset, delete unapproved copies, require `scout` to re-fetch and obtain user confirmation. |
| **Unauthorized Execution**: Any role other than `runner` runs build, test, lint, compile, or render commands | **INVALIDATE RESULT** — Discard the unverified build/test claim and force `runner` to execute from scratch. |
| **Skipped Goldfish Audit**: Pipeline advances to the next stage without a fresh `goldfish` `PASS` after a change | **HALT PIPELINE** — Block handoff until a fresh zero-history `goldfish` audits the current state. |
| **Silent Re-Auditing**: Reusing a previous `goldfish` session instead of spawning a fresh isolated one | **VOID AUDIT** — Invalidate the verdict and spawn a new ephemeral `goldfish`. |
| **Variant Ban Breach**: Using a forbidden tool or pattern (e.g., robotic TTS in video, hardcoded secrets in code) | **STRIKE & REJECT** — Delete the offending artifact and force the responsible role to regenerate using approved tools. |
| **Workspace Clutter**: Temp logs, cache dirs, or stale drafts left in `./` | **AUTO-ARCHIVE / PURGE** — Move stale versions to `./_archive/` and delete temp files while protecting `./assets/` and final deliverables. |

### Sanction Log Entry
Whenever `enforcer` triggers a sanction, it records a concise strike notice to the coordinator:
- **Offender:** `<role>`
- **Rule Broken:** `<violation>`
- **Sanction Applied:** `<action taken>`
- **Required Remediation:** `<who must redo what>`
