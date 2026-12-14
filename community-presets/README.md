# GTA6 Community Preset — RTX 5080 + Ryzen 9 7950X3D · vodka · 30 fps locked · fidelity-first

**TL;DR:** DLSS **Balanced** + FG 2× + Reflex boost + loader RCAS, 30 fps hard lock, `depth_of_field = off` (fixes blurry distance), `rt_local_shadows = low` (fixes night black blocks — required on vodka), water reflections at legal maxes (1024/512) + `ssro_sample_count = 8`, `tex_lod_scale_*` at title console defaults (fixes texture pop-in while driving).

Verified in play 2026-12-13/14 on: RTX 5080 16 GB (driver 617.42) · Ryzen 9 7950X3D · 32 GB DDR5-6000 · Win11 Pro · 3840×2160 · Xbox Series dump v1.0.2.1. **Results:** locked 30.0 fps through traffic/club/night-city (≈60 presented via FG), GPU wait 0.0 ms, VRAM ~13.6–13.9 / 14.5 GB, zero crashes, zero dropped draws.

Preset file: [`settings-rtx5080-30fps-fidelity.ini`](settings-rtx5080-30fps-fidelity.ini) — copy over `%APPDATA%\app.skuza.vodka\data\7952987A\settings.ini` **with the game closed**, then launch and check the boot log (§ verify below). On smaller cards: cut `ssro_sample_count` to 4 and `texture_streaming_quality`/`particle_quality` to high first.

> Engine note: we run vodka v0.7.0 with community PRs merged locally (see the repo README). Nothing in this preset **requires** the fused build — every tested knob is a stock vodka `settings.ini`/env knob. The fused build adds perf fixes (#1210 EcoQoS etc.) and the optional `LARP_TEXTURE_BIAS` sampler easing; all of that is on by default and harmless on a stock exe.

## Install

1. Put `settings-rtx5080-30fps-fidelity.ini` at `%APPDATA%\app.skuza.vodka\data\7952987A\settings.ini` (rename; game fully closed).
2. In the vodka launcher Graphics page: Series X console, resolution 3840×2160 (or your native), RT = hardware, shader heap at your last working value.
3. Launch. **Verify in `%APPDATA%\app.skuza.vodka\logs\launcher.log`:**
   - the boot line reads `settings … options set: …` and includes your keys
   - there are **no `is not a value` WARN lines** (this is the #1 silent failure mode on this loader — out-of-menu values fall back to defaults with only a WARN)
   - `sharpening: AMD RCAS … strength=0.3` and `screen effects left out (… depth_of_field …)` appear

## What each notable choice does (evidence, not vibes)

| Setting | Why |
|---|---|
| `depth_of_field = off` | The single biggest picture win. Title default blurs the distant world behind a focus pass; off = everything sharp. Confirmed by user A/B ("looks better now") and by the loader's own shader translation (`screen effects left out`). Restart required (start-only bake). |
| `rt_local_shadows = low` | **Bug lock, not a quality dial.** `high`/`medium` produce pure-black 16×16 blocks at night on vodka-family loaders (bisected; upstream #1183/#740/#1431). Everything else can stay high. |
| `upscaler_mode = balanced` | Quality/ultra carry a visual-trails bug on this game (RTX-50 reports) and can't hold 30 on a 5080 (measured 24–26 twice). Balanced holds the floor and hides most upscale softness once DOF is off + RCAS is on. |
| `upscaler_sharpening = 0.3` (RCAS) | The loader's own AMD RCAS on the DLSS output — restores bite the denoiser takes away. **Discrete values only (0.1–1):** a value like 0.35 is *rejected with a WARN* and you silently get 0.2. Verify `strength=` in the boot log. |
| `water_reflection_res_x/y = 1024/512` | Legal maxes are 1024/512 — many guides float 1280/640, which the loader **rejects**, silently running 512/256 (4× fewer reflection pixels = crap water). |
| `ssro_sample_count = 8` | Screen-space reflection ray samples on water, 4× default. Cost measured zero on this rig (fps locked, gpu_wait 0.0). Biggest water upgrade available — the title has no ray-traced water. |
| `tex_lod_scale_* = 2/4/8/1/4/8` | The title's **own console defaults**. Community "optimization" (1/1/1/1/2) starves the streaming pump → textures pop in and trees warp for seconds while driving fast. Resetting to console values fixed it (VRAM was never the problem: `no_room=0`). |
| `tree_quality = medium` | `high` = the same pop-in behavior with no visible win at Balanced render scale. |
| `global_illumination_quality = high` | `ultra` is the ONE settings-table knob with a genuine visible gain (RTX-50 reports confirm; the loader had a GI bug fixed in v0.7.0) but costs ~1–2 fps. If your floor has headroom, ultra is legitimate. |
| lighting / subsurface / volumetrics `high` | Their `ultra` tiers are **dead knobs** (single-step; nsight traces + community A/Bs show no visible change, some cost). High is the real ceiling. |
| `texture_streaming_quality`, `particle_quality` = ultra | Free on this VRAM budget; keep. |
| `frame_generator = dlss` (explicit) | If this says `default`, FG can be silently locked out all session (`generated=0`). Pin it. |
| `motion_blur = off`, `first_person = off` | Clean image; taste. |

## Loader gotchas (read before trusting ANY settings guide, including this one)

- **The F10 menu lies sometimes.** Menu edits (upscaler mode, sharpening) have silently failed to persist here more than once. The `settings.ini` file + boot log are the only sources of truth.
- **Every value is validated against a discrete menu** (`default, off, 0.1, 0.2, …`). Out-of-menu numbers are ignored *with only a WARN* — never clamped. After any edit, grep the new boot log for `is not a value`.
- `When::Start` knobs (DOF etc.) need a full restart to retranslate shaders; `When::Now` knobs apply at next title start.
- Cold start dips to ~20 fps for the first minute while caches warm = normal. Settings edits cost **zero** shader rebuilds (log shows pipelines reused).

## Known open bugs at these settings (not caused by the preset)

- Character hair renders slightly translucent against backlight (scalp visible) — matches larpcity/larp#5822; per that thread, `rt_directional_shadows = medium` is the mitigation lever if it bothers you (we keep high; your call).
- Reflection shimmer on fast-moving water is the DLSS Balanced floor; raising the upscaler mode trades the 30 floor and brings the trails bug.
