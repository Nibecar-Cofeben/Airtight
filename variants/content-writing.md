# Variant: Content writing & docs

For technical documentation, blog posts, launch copy, scripts, or whitepapers. Initialise with `--variant content-writing` (add `--require-run` if using markdown/link/spell linters).

## Role mapping

| Role | Does |
| :--- | :--- |
| `architect` | `spec.md`: audience, thesis, outline, tone, word-count budget, non-goals. `criteria.md`: measurable checks (reading level, required sections, max length, claims that must cite a source). |
| `scout` | Gathers primary sources, quotes, stats, product specs, and reference links from outside `./` into `assets/sources/`; user confirms before any claim is written. |
| `maker` | Writes the draft (Markdown, MDX, copy deck) strictly from the outline and confirmed sources. Does not invent statistics or quotes. |
| `specialist` | Fact-checking & editorial/SEO layer: verifies every number, date, quote, and link against `assets/sources/`; tunes headings, metadata, and scannability. |
| `runner` | Runs automated checks via `airtight run`: markdown linter, spellcheck, dead-link checker, word-count / frontmatter validator, or static docs build. |
| `goldfish` | Audits the draft against `criteria.md` with zero prior context: clarity, structure, unsupported claims, tone drift, jargon, and whether a first-time reader follows the argument. |
| `enforcer` | Sanctions unsourced stats, unconfirmed external quotes, skipped fact-check, or leftover draft copies (`*-old.md`, `*.bak`). |
| `wildcard` | Pull-quotes, social snippets, glossary tables, or frontmatter tags inside `./`. |

## Bans (STRIKE & REJECT)

- No fabricated statistics, benchmarks, quotes, or citations. Every factual claim must trace to a confirmed source in `assets/sources/` or an explicit user input.
- No filler intros ("In today's fast-paced world...") or unrequested AI clichés.
- No broken links or unverified code snippets in technical docs (code examples must be verified by `runner` if executable).

## Gates specific to writing

- **Source check before polish:** `specialist` verifies all claims against `assets/sources/` before the final `goldfish` pass.
- **Cold-read test:** `goldfish` must read the piece as a naive target reader and flag any undefined acronym or logical jump.
