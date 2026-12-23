# Variant: YouTube thumbnails

For high-CTR YouTube thumbnails (`1280×720` JPG) designed to win cold Browse traffic without AI-slop aesthetics. Initialise with `--variant youtube-thumbnails --require-run`.

## Zero-assumptions intake (must be filled in `spec.md` before building)

- **Language** of the video and thumbnail (must match the audience; never mix languages).
- **Exact YouTube title** (the thumbnail must open the curiosity gap, never repeat the title).
- **Niche visual signal** that identifies the topic in `< 0.5 s` (e.g. map, flight path, app logo, object).
- **Single accent color** besides black/white/gray.
- **Thumbnail copy** (2–4 words max).

## Role mapping

| Role | Does |
| :--- | :--- |
| `architect` | Concept brief, title pairing, 3-element layout, accent color, headline copy (2–4 words), and `criteria.md` (readability at `320×180`, safe bottom-right corner, zero title repetition). |
| `scout` | Real brand logos/icons (never AI-redrawn), clean reference photos, or competitive thumbnail benchmarks into `assets/`; user confirms before use. |
| `maker` | Clean text-free base artwork (`image-generator` or real photography) — zero text, zero letters, zero watermarks. |
| `specialist` | Crisp HTML/CSS typography & real-logo compositing rendered with headless browser (Playwright + Google Fonts such as `Libre Baskerville` serif or `Montserrat Black`), never AI-baked text. |
| `runner` | Executes compositing script, JPEG export (`1280×720`, quality 92), post-JPEG `320×180` downscale, and dark-mode feed mockup via `airtight run`. |
| `goldfish` | Fresh zero-history audit inspecting BOTH the `1280×720` final JPG and the **post-JPEG `320×180`** preview alongside the exact title. Checks `< 0.5 s` cold comprehension, contrast, AI-slop absence, and bottom-right timestamp clearance. |
| `enforcer` | Sanctions AI-baked text, `impact.ttf`, generic cartoon faces, >3 elements, title duplication, mixed languages, or skipped `320×180` post-JPEG check. |
| `wildcard` | Copy-pasteable metadata sheets, A/B test pairing tables, filename inventory. |

## Visual direction (editorial poster standard)

- **3-element rule:** 1 primary focal subject + 1 low-contrast niche signal + 1 short headline (2–4 words). No filler.
- **Background:** Minimalist dark void, deep slate, or pure white with clean negative space for the text.
- **Lighting:** Single dramatic overhead spotlight or extreme contrast separating subject from background.
- **Subject:** Real object close-up, pitch-black silhouette with rim lighting, or smooth anonymous faceless matte figure (never cartoon AI faces or cold wooden dummies).
- **Color discipline:** Neutral base + **1 single saturated accent color** guiding the eye.
- **Typography:** Authoritative editorial serif (`Libre Baskerville` / `Georgia`, sentence case) for documentary intrigue, or `Montserrat Black` for direct pain/alert hooks. Clean shadow/scrim only; no cheap neon outlines.
- **Safe zone:** Keep the bottom-right corner uncluttered for YouTube's duration timestamp.

## Mandatory gates

1. **Clean base gate:** Confirm the base image has zero AI-generated text, letters, logos, or watermarks before compositing.
2. **Post-JPEG `320×180` gate:** Downscale the **already-compressed** `1280×720` JPG to `320×180` and inspect readability + dark-mode contrast.
3. **Final goldfish audit:** Must receive `1280×720` JPG, `320×180` post-JPEG PNG, exact YouTube title, and `criteria.md`.
4. **A/B testing discipline:** Pair **2 genuinely different angles** (e.g. editorial intrigue vs direct pain) and let the test run at least **48–72 hours** before pausing.

## Bans (STRIKE & REJECT)

- Generic AI cartoon faces or cold wooden mannequin/Pinocchio figures.
- AI-generated text baked into the base image, or `impact.ttf`.
- Repeating the YouTube title inside the thumbnail copy.
- Mixing thumbnail language with a different video/audience language.
- More than 3 visual elements or competing accent colors.
