# Variant: HyperFrames Video Production

Use this variant for programmatic motion graphics, short-form reels (`9:16`), launch films (`16:9`), or explainers built with HyperFrames (`HTML + CSS + GSAP`) + FFmpeg.

## Role Mapping

| Core Role | Domain Specialization | Concrete Responsibilities |
| :--- | :--- | :--- |
| **`architect`** | Scriptwriter & Creative Director | Writes retention-optimized scripts, 0–3s anti-swipe hooks, timestamps, palette, typography, and visual direction. |
| **`scout`** | Asset & Reference Scout | **Only** role allowed outside `./` to fetch logos, fonts (`.woff2`), screenshots, or facts; copies to `./assets/` and asks user confirmation. |
| **`maker`** | Visual Actuator | Implements approved script in deterministic HTML + CSS + GSAP (`data-*`, `class="clip"`, seek-safe timelines). Never compiles or renders. |
| **`specialist`** | Audio Actuator | Generates **local neural TTS** (F5-TTS, CosyVoice 2, Kokoro, Chatterbox, Fish Speech) and local SFX (AudioLDM2 / Stable Audio) with CPU/RAM offload if needed; normalizes via FFmpeg `loudnorm` (`-14 LUFS`) into `./assets/audio/`. |
| **`runner`** | Render & Export Technician | **Only** role allowed to run `npx hyperframes check`, `npx hyperframes snapshot`, renders, and FFmpeg mux/export (`ffprobe` verified). |
| **`goldfish`** | Frame & Cut Auditor | Fresh subagent after **every** change (script, 0–1.5s Hook Gate, keyframe snapshots, final `.mp4` + audio). Zero memory of earlier drafts. |
| **`enforcer`** | Production Police | Auto-sanctions robotic TTS, unconfirmed external assets, skipped Hook Gate, or leftover `.tmp_render` / stale files. |
| **`wildcard`** | Production Assistant | Cue sheets, subtitle timing tables, or asset inventories inside `./`. |

## Variant-Specific Bans (Auto-Sanctioned by `enforcer`)
- **Zero Robotic TTS:** `pyttsx3`, Windows SAPI, and default `edge-tts` are strictly banned. Only local neural TTS at natural speed (`atempo = 1.0`) is allowed.
- **No Unchecked Renders:** `npx hyperframes check --json` must pass with 0 errors and keyframe snapshots must be inspected before final render.
- **Hook-First Gate:** Build and audit `0.0s–1.5s` before generating full-length audio or rendering the entire timeline.
