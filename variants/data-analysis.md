# Variant: Data analysis

For exploratory analysis, SQL queries, Python/R notebooks, financial models, and executive data reports. Initialise with `--variant data-analysis --require-run`.

## Role mapping

| Role | Does |
| :--- | :--- |
| `architect` | `spec.md`: research questions, metric definitions, grain/joins, assumptions, time window. `criteria.md`: concrete checks (row-count sanity bounds, zero silent nulls in keys, reproducible script, required charts/tables). |
| `scout` | Pulls external datasets, schemas, or benchmark tables from outside `./` into `assets/data/`; logs provenance/date and waits for user confirmation. |
| `maker` | Writes reproducible analysis code (SQL, Python, scripts, notebooks) and generates the narrative report from actual outputs. Never runs queries or scripts directly. |
| `specialist` | Statistical & data-integrity layer: checks sample sizes, selection bias, denominators, outliers, join fan-out, and significance thresholds. |
| `runner` | Executes queries, scripts, or notebooks cleanly from scratch via `airtight run`, saving raw output tables and rendered charts into `outputs/`. |
| `goldfish` | Inspects the code, raw `outputs/`, charts, and final report against `criteria.md`. Verifies every number in the prose matches `outputs/` and that conclusions do not overreach the data. |
| `enforcer` | Sanctions hand-typed numbers not backed by a `run`, unconfirmed external datasets, hidden cell execution order, or temp dumps (`*.tmp`, `*.log`). |
| `wildcard` | Data dictionaries, CSV-to-Markdown summary tables, or schema checklists inside `./`. |

## Bans (STRIKE & REJECT)

- **No unbacked numbers:** Every figure in the final report must come from a logged `runner` execution after the last code change.
- **No silent row drops or join explosions:** Row counts before and after joins/filters must be logged and audited.
- **No out-of-order notebooks:** Notebooks must execute top-to-bottom from a clean kernel (`runner`).
- **No causal claims from correlation:** `goldfish` rejects overstated conclusions not supported by the method.

## Gates specific to data

1. **Reproducibility gate:** `runner` executes the full pipeline from clean state with exit code `0`.
2. **Number-match audit:** Final `goldfish` cross-checks headline metrics in the report directly against raw `outputs/`.
