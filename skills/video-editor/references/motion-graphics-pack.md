# Lightweight Motion Graphics Pack

Unified, zero-dependency reference distilling the best lightweight patterns from the AI motion-graphics ecosystem into primitives that run directly inside **Video Studio** (`agy-video-plugin`).

No GPU, Python venv, or desktop apps (After Effects / JianYing) are required.

---

## 1. Film Style Recipes (inspired by `lemomo-ai/lemo-opuscar`)

Pick one style and apply its pairing directly in `apply_edit_plan` (filters, generators, caption presets, transitions, and motion):

| Style | Visual Vibe | Filter Preset | Caption Preset | Animation | Transition | Generator Palette |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Neon Tubes** | Dark synthwave glow, crisp high-contrast | `"vivid"` | `"neon"` | `"pop"` | `"zoom-in"` (0.25s) | `["#09090b", "#7c3aed", "#06b6d4"]` |
| **Editorial Magazine** | Clean serif-like hierarchy, airy pacing | `"fade"` | `"editorial"` | `"fade"` | `"crossfade"` (0.35s) | `["#fafaf9", "#e7e5e4", "#18181b"]` |
| **Retro Terminal** | High-contrast monochrome tech / devlog | `"noir"` | `"minimal"` | `"typewriter"` | `"wipe"` (0.20s) | `["#052e16", "#16a34a", "#000000"]` |
| **Warm Documentary** | Organic filmic contrast, gentle rhythm | `"warm"` | `"subtitle"` | `"fade"` | `"crossfade"` (0.40s) | `["#292524", "#d97706", "#fef3c7"]` |
| **Kinetic Promo** | Bold punchy SaaS / product launch | `"cinematic"` | `"bold-pop"` | `"bounce"` | `"slide-left"` (0.25s) | `["#0f172a", "#3b82f6", "#f8fafc"]` |
| **Vintage 16mm** | Faded nostalgia, soft vignette | `"vintage"` | `"pill"` | `"slide-up"` | `"fade-black"` (0.40s) | `["#451a03", "#a16207", "#fef08a"]` |
| **Cool Minimal** | Crisp studio daylight, clean cuts | `"cool"` | `"minimal"` | `"slide-up"` | `"crossfade"` (0.30s) | `["#f1f5f9", "#38bdf8", "#0f172a"]` |

**Quick polish tips:**
- Add `vignette: 0.25–0.45` on dark styles (*Neon Tubes*, *Vintage 16mm*) for depth.
- Pair `bold-pop` / `neon` hooks with a single `highlightWord` on the key verb or noun.

---

## 2. Shot & Pacing Recipes (inspired by `Vincentwei1021/video-shotcraft`)

Composable 1.5–3.5s shot cards using Video Studio's native `motionPreset`, `transitionIn`/`Out`, `mask`, and `keyframes`:

### Hook Reveal (0.0s–2.0s)
- Clip: high-contrast visual or `title-card` generator
- Motion: `apply_motion_preset` with `"punch-in"`
- Caption: 2–5 words, `preset: "bold-pop"`, `animation: "pop"`, `y: -0.05..0.10`
- Transition out: `"zoom-in"` (`0.25s`) or `"slide-left"` (`0.25s`)

### Beat-Cut Montage (energy section)
- First run `detect_beats` with `addMarkers: true` on the music track (pure-Node, zero Python).
- Cut B-roll clips on every **2nd or 4th beat marker** (120 BPM → 1.0s or 2.0s cuts).
- Alternate `"ken-burns-in"` and `"pan-left"` / `"pan-right"` so static frames always breathe.
- Keep `duckUnderSpeech: true` on the music clip if voiceover is present.

### Proof / Before-After Split
- Layer Clip B on an `overlay` track above Clip A.
- Set `mask: { shape: "split-v", radius: 0.5 }` (or `"split-h"` for vertical 9:16).
- Animate a short caption label (`"minimal"` or `"pill"`) inside the safe zone (`y: 0.32..0.46`).

### Spotlight PiP Commentary
- Place talking-head or avatar clip on an `overlay` track.
- Set `mask: { shape: "circle" }` or `{ shape: "rounded", radius: 0.12 }`, `scale: 0.35`, bottom-left (`x: -0.58, y: 0.42`) away from the right-edge social rail.

### Clean Outro Lockup (last 2.0s–3.0s)
- Visual: `"gradient"` or `"title-card"` generator with slow `"ken-burns-out"`.
- Caption: short CTA (e.g., `"Try it today"`) with `animation: "fade"`.
- Audio: `fadeOutSec: 0.6` on music, `transitionOut: { type: "fade-black", durationSec: 0.4 }`.

---

## 3. Code-Rendered Prompt Patterns (inspired by `awesome-opus5-5-videos`, `opus-video-prompts`, `ClaudeAnimationBase`)

When drafting a new video from scratch with no footage yet:

1. **Structure first (Beat Sheet):** Define `Duration`, `AspectRatio` (`9:16` or `16:9`), `BPM`, `Hook (0–2s)`, `Body Beats (2–3 shots)`, and `CTA (last 2s)`.
2. **One cohesive style:** Pick a row from Section 1 and reuse its exact palette + caption preset across all clips so the edit looks directed rather than random.
3. **Rule of 3–6 words:** Every caption chunk holds 3–6 words max, timed tightly to speech or beat hits.
4. **Dead-air cleanup:** For talking-head clips, run `detect_silences` / `auto_jump_cut` *before* adding music markers or captions.
5. **Character / hand-painted vibes:** Use warm/vintage filters, slightly rounded masks, `bounce` / `slide-up` text animations, and gentle `ken-burns` motion for an expressive cartoon-like cadence without requiring p5.js rendering.

---

## 4. Optional Heavy Upgrades (External / GPU Machine Only)

These repos from the ecosystem are **not bundled** here to keep `agy-video-plugin` lightweight and zero-dependency:

- **Audio analysis upgrade:** [`librosa/librosa`](https://github.com/librosa/librosa) — Python alternative when you need chroma/tempo-curve/HPSS features beyond the built-in zero-dep `detect_beats` tool.
- **Shaders:** [`patriciogonzalezvivo/lygia`](https://github.com/patriciogonzalezvivo/lygia) — reusable GLSL/WGSL shader blocks for custom WebGL scenes.
- **3D physics & postprocessing:** [`pmndrs/react-three-rapier`](https://github.com/pmndrs/react-three-rapier) and [`pmndrs/react-postprocessing`](https://github.com/pmndrs/react-postprocessing) — best run in a standalone Remotion/R3F project on a GPU workstation, then imported as MP4 clips into Video Studio.
- **Gaussian splats:** [`sparkjsdev/spark`](https://github.com/sparkjsdev/spark) — 3D Gaussian Splatting renderer for Three.js.
- **Desktop motion graphics:** [`Dakkshin/after-effects-mcp`](https://github.com/Dakkshin/after-effects-mcp) — requires Adobe After Effects running locally on macOS/Windows.
