# Variant: Frontend & UI

For web interfaces, design systems, landing pages, interactive dashboards, and responsive components. Initialise with `--variant frontend-ui --require-run`.

## Role mapping

| Role | Does |
| :--- | :--- |
| `architect` | `spec.md`: layout structure, user flows, breakpoints, states (loading, empty, error), design tokens. `criteria.md`: concrete visual and functional checks (desktop + mobile widths, contrast ratios, keyboard navigation, zero overflow). |
| `scout` | Fetches brand assets, icons, fonts, design references, or component docs from outside `./` into `assets/`; user confirms before use. |
| `maker` | Implements markup, styles, components, and client interactions inside `./` without running builds, dev servers, or browser captures. |
| `specialist` | Accessibility & motion layer: semantic HTML, ARIA, focus states, reduced-motion fallbacks, color contrast (WCAG AA+), and responsive polish. |
| `runner` | Runs typecheck, build, lint, headless browser screenshots (desktop + mobile), and Lighthouse/a11y checks via `airtight run`, saving captures to `outputs/screenshots/`. |
| `goldfish` | Actually opens the rendered screenshots (desktop + mobile) alongside `criteria.md`. Checks layout alignment, text clipping, overlap, contrast, empty/error states, and visual hierarchy—never approves from CSS alone. |
| `enforcer` | Sanctions approving UI without screenshots, unconfirmed external images/fonts, maker-run dev servers, or stale capture folders. |
| `wildcard` | Token tables, SVG optimization inside `./`, or fixture JSON for mock states. |

## Bans (STRIKE & REJECT)

- **No blind UI approval:** `goldfish` must inspect real rendered screenshots produced by `runner` after the last edit.
- **No broken mobile layout:** Horizontal overflow or clipped text at mobile viewport (`375px`–`390px`) is an automatic `FAIL`.
- **No placeholder lorem ipsum or broken images** in the final deliverable unless explicitly requested in `spec.md`.
- **No external hotlinked fonts/images** when local assets are required by `criteria.md`.

## Gates specific to UI

1. **Build + capture gate:** `runner` builds cleanly and captures at least desktop (`1440px`) and mobile (`390px`) screenshots.
2. **Visual audit:** Fresh `goldfish` opens the screenshots and verifies every visual and responsive criterion.
