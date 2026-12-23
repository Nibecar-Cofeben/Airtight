# Variant: HyperFrames video

For programmatic video built as HTML + CSS + GSAP and rendered with HyperFrames and FFmpeg (vertical shorts, launch films, explainers). Initialise with `--variant hyperframes-video --require-run`. Also load the installed `hyperframes` skills (`hyperframes`, `hyperframes-core`, `hyperframes-cli`); this variant adds the team structure on top of them and does not replace them.

## Role mapping

| Role | Does |
| :--- | :--- |
| `architect` | Script and creative direction: a hook that works in the first 3 seconds, per-scene timings, voice-over text, palette, type, safe zones. `criteria.md` lists measurable checks (duration, resolution, text per scene, hook beat at 0 to 1.5 s). |
| `scout` | Logos, fonts (`.woff2`), screenshots, facts, reference footage into `assets/`; user confirms before use. |
| `maker` | The visual layer: `index.html` + sub-compositions, CSS, seek-safe GSAP timelines, `data-*` timing attributes. Never renders. |
| `specialist` | The audio layer: local neural TTS and SFX, normalised into `assets/audio/` with exact per-clip durations. |
| `runner` | `npx hyperframes check`, `snapshot`, render, FFmpeg mux/export, `ffprobe` verification, all via `airtight run`. |
| `goldfish` | Audits script, the 0 to 1.5 s hook snapshot, key-frame snapshots, and the final `.mp4` with sound. Must actually view frames and listen or inspect audio, not just read HTML. |
| `enforcer` | Sanctions banned TTS, skipped hook gate, unconfirmed assets, leftover render temp dirs. |
| `wildcard` | Subtitle timing tables, asset inventory, caption text files. |

## Specialist: audio rules

- **Banned:** `pyttsx3`, Windows SAPI, `edge-tts` as default. Any robotic, raspy, noisy, or sped-up voice is a strike.
- **Real human reference first:** For zero-shot voice cloning (`Qwen3-TTS-1.7B-Base`, `F5-TTS`, `Chatterbox`, etc.), prefer a clean, dry **real human reference** (Public Domain, CC0, or user-provided) verified free of background noise and harsh vocal fry before generating the full script. Always audition a short preview clip first.
- **Use local neural models:** Qwen3-TTS, F5-TTS, CosyVoice 2, XTTS-v2, Kokoro, Chatterbox, Fish Speech; SFX with AudioLDM2 or Stable Audio. Apply CPU/RAM offload if VRAM is short.
- **Natural speed & voice-first sync:** `atempo = 1.0`. Generate and Whisper-verify voice clips *before* locking scene durations so visuals never outrun the narration. If the script is too long, shorten the script, never accelerate the voice.
- **Normalise:** `loudnorm=I=-14:TP=-1.5:LRA=11`. Do not low-pass at 12 kHz (introduces an audible artefact); verify the `11.5–12.5 kHz` band stays clean.
- Report model name, reference origin/license, device, sample rate, Whisper verification score, and exact duration of each clip. The runner checks them with `ffprobe`.

## Gates specific to video

1. **Hook first.** Before full voice-over or a full render: `maker` builds only 0 to 1.5 s, `runner` snapshots it, a fresh goldfish judges it (does it stop the scroll? is text legible and inside safe zones?). Only then continue.
2. **Registry & native framing.** Query `npx hyperframes catalog` and install reusable blocks via `npx hyperframes add` before hand-building named visuals. Match background asset aspect ratio to the target frame (never stretch/crop `16:9` stills heavily into `9:16` Shorts, which amplifies grain/compression noise).
3. `npx hyperframes check` must report 0 errors.
4. **Render quality.** Export H.264 `yuv420p`, `bt709`, high bitrate (`-crf 15–18` or clean target bitrate for `1080p`), `AAC 48 kHz`.
5. Final goldfish gets: the `.mp4`, key-frame snapshots, the script, and `criteria.md`. It checks sync between voice and scenes, text overlap, safe zones, contrast, visual grain/artifacts, audible artefacts, and loudness.

## Bans (STRIKE & REJECT)

- Robotic, raspy, noisy, or accelerated TTS (above).
- Empty dark SaaS card templates (`#04070d` / `#050505` with floating 2D CSS cards) as opening scenes.
- Heavily upscaled or wrong-aspect-ratio background plates causing visible grain.
- Rendering or exporting by anyone but `runner`.
- Using brand assets that the user flagged as unusable (record those in `criteria.md`).
- Fonts or assets referenced from outside `./` instead of local copies.

## Hygiene note

When running `airtight hygiene`, protect final output folders used by the project (e.g. `--protect storage,assets,renders,dist,src`).

## Extending beyond HyperFrames

Keep the same mapping for other motion/video stacks (Remotion, After Effects scripting, Blender): swap the `maker` toolchain and `runner` commands, keep the hook gate and the audio rules.
