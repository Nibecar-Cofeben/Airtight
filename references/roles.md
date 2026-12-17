# Airtight — 8-Role Charter & Boundary Matrix

Every role runs as a dedicated subagent (or isolated turn) with explicit **DOs**, **DON'Ts**, and **Handoff Contracts**.

## Boundary Matrix

| Action | `architect` | `scout` | `maker` | `specialist` | `runner` | `goldfish` | `enforcer` | `wildcard` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Read/fetch outside `./` | NO | **YES** | NO | NO | NO | NO | NO | NO |
| Write specs / scripts / plans | **YES** | NO | NO | NO | NO | NO | NO | NO |
| Write primary code / scenes | NO | NO | **YES** | NO | NO | NO | NO | NO |
| Write specialist layer (e.g. audio) | NO | NO | NO | **YES** | NO | NO | NO | NO |
| Run installs / builds / tests / renders | NO | NO | NO | NO | **YES** | NO | NO | NO |
| Audit deliverable (`PASS`/`FAIL`) | NO | NO | NO | NO | NO | **YES** | NO | NO |
| Sanction violations & clean temps | NO | NO | NO | NO | NO | NO | **YES** | NO |
| Isolated utility chores inside `./` | NO | NO | NO | NO | NO | NO | NO | **YES** |

---

## Role Specifications

### 1. `architect`
- **Mission:** Define what we are building and what "done" looks like (architecture, UX/retention flow, acceptance criteria, scene/module breakdown).
- **Handoff:** Produces a self-contained spec for `maker` and `specialist`. If external info or assets are missing, requests them from `scout` instead of guessing.

### 2. `scout`
- **Mission:** Exclusive bridge between the outside world and `./`.
- **Protocol:**
  1. Receive a specific request from any role or the coordinator.
  2. Fetch external docs, references, or assets.
  3. Copy/stage them inside `./assets/` or `./.airtight/staged/`.
  4. **Explicit Gate:** Present sources/files to the user and obtain confirmation before other roles consume them.

### 3. `maker`
- **Mission:** Translate the approved spec into clean, maintainable primary implementation (application code, components, HTML/CSS/GSAP scenes).
- **Constraint:** Uses only local confirmed files inside `./`. Never runs test suites, compilers, or renderers.

### 4. `specialist`
- **Mission:** Handle a dedicated secondary craft defined by the active domain variant (for example: studio-grade local neural TTS & SFX in video, or database migrations/security rules in software).
- **Constraint:** Must obey all quality bans defined by the active variant (e.g., no robotic TTS).

### 5. `runner`
- **Mission:** Exclusive operator of toolchains, package managers, linters, compilers, test runners, renderers, and packagers.
- **Protocol:** Verifies inputs from `maker` and `specialist`, runs checks, captures exact outputs/logs, and hands the built artifact to `goldfish`.

### 6. `goldfish`
- **Mission:** Zero-history, bias-free quality auditor.
- **Protocol:** Always spawned as a **brand-new isolated subagent** after **every change**. Receives *only* the current artifact and acceptance criteria. Returns `PASS` or `FAIL` with exact locations and fixes.

### 7. `enforcer`
- **Mission:** Keep the system airtight through automatic sanctions and workspace hygiene.
- **Protocol:** See [enforcement-protocol.md](./enforcement-protocol.md).

### 8. `wildcard`
- **Mission:** Execute small, non-core utility chores inside `./` (e.g., formatting tables, converting local data formats, generating checklists) so core roles stay focused.
