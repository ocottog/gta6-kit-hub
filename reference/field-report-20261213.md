# Field Report — vodka-opt 24-PR lane, full tuning session 2026-12-13/14

Status: **stable / daily driver.** Locked 30 fps floor holds through traffic, club scene, and driving; zero crashes, zero drops, VRAM inside budget. All findings below are from *this machine* (RTX 5080 16 GB, driver 617.42, Ryzen 9 7950X3D, 32 GB DDR5-6000, Win11 Pro 26300) against `game_scarlett_master.exe` (Xbox dump v1.0.2.1-CYBERLEEK) on the 24-PR fused exe.

- Golden exe: `vodka.exe` **`2c5a6bf5d2ca172a7dbc6abb78c895d3d56c601b60e9df0fe7a74f90f3ae1145`** (27,956,224 B), HEAD `ab5ea48` on `w4/verified` (official vodka v0.7.0 `ad61e457` + 24 commits).
- Live `settings.ini` at report time: SHA-256 `4af8eeae9fe468df522fbfdc3a5cea1f07cba19031d6c776359070d4eaf3e8b4` — committed as `reference/settings.ini`.
- Telemetry source: `%APPDATA%\app.skuza.vodka\logs\launcher.log`.

---

## 1. Final working settings (the exact working profile)

File: `%APPDATA%\app.skuza.vodka\data\7952987A\settings.ini` (vodka reads its OWN copy — larp-family forks share it via pinned `LARP_DATA_DIR`; new forks inherit these, change per-runtime).

### `[picture]`
| key | value | note |
|---|---|---|
| upscaler | dlss | |
| upscaler_mode | **balanced** | quality/ultra modes = trails bug (funk-larp #10); quality also can't hold 30 here |
| upscaler_sharpening | **0.35** | loader's AMD RCAS on DLSS output; menu writes can silently fall back to 0.2 — verify in boot log |
| ray_reconstruction | on | |
| frame_generation | 2x (dlss) | FG×2 over 30 base = ~60 presented |
| frame_rate | 30 | hard lock, the floor we tune against |
| reflex | boost | |
| motion_blur | off | |
| first_person | off | |
| frame_generation_ui | on | |

### `[untested]`
| key | value | note |
|---|---|---|
| rt_directional_shadows | high | **see hair bug §4 — open decision** |
| rt_local_shadows | **low** | LOCKED — `high`/`medium` produce night black 16×16 blocks (vodka #1183/#740/#1431); only fix is low |
| directional_shadow_quality | low | |
| local_shadow_quality | high | |
| global_illumination_quality | **high** | ultra = visible improvement but cost; reverted to hold floor (see §3) |
| lighting_quality | high | ultra = DEAD KNOB (one-step; #1734 A/B no visible change) |
| subsurface_scatter_quality | high | ultra = dead knob |
| volumetrics_lighting_quality | high | ultra = dead knob (single-step, read-and-discard per trace) |
| texture_streaming_quality | ultra | free, keep |
| particle_quality | ultra | free, keep |
| texture_quality | high | |
| bvh_quality | high | |
| tree_quality | **medium** | high = pop-in + warped trees while driving fast; reverted (§3) |
| tree_tessellation_enabled | off | |
| grass_lod | 1.5 | |
| lod_scale | 1.25 | OFF-LIMITS per policy (user: don't touch LOD knobs) — this value is historical, not re-litigated |
| tex_lod_scale_global | 2.0 | title console default (restored §3) |
| tex_lod_scale_buildings | 4.0 | title console default |
| tex_lod_scale_objects | **8.0** | title default, BUT loader menu only accepts ≤4 — file value is read by the title path; loader boot log warns `8.0 is not a value, ignored` (see §5) |
| tex_lod_scale_lod | 1.0 | title default |
| tex_lod_scale_slod1 | 4.0 | title default |
| tex_lod_scale_slod2 | 8.0 | title default |
| max_tex_upgrades_per_frame | 40 | |
| manual_mip_bias | 0 | title default — texture-bias port does its own easing |
| water_reflection_res_x/y | 1280 / 640 | **REJECTED by loader** (only 256/512/1024 + 128/256/512 allowed) → silently runs at default (see §5) |
| water_reflection_ssr | on | |
| volumetrics_raymarch_resolution_unclamped | off | |
| depth_of_field | **off** | THE fix for "blurry up ahead" (§3) — start-only, must restart |

### Env switches in play (all optional, all reversible)
- `LARP_TEXTURE_BIAS` = auto (default ON; ported commit `bc041b4`) — eases the title's upscaler secondary LOD bias by render scale (Balanced→0.79). Confirmed live in boot log (`mode=Auto, scale=0.58`); zero measured cost. Off-switch: `LARP_TEXTURE_BIAS=off`.
- `LARP_MIP_BIAS` = unset (dormant). NVIDIA §3.5 compensation for DLSS upscale blur (`auto`=−1.585 at 58%, `auto-soft`=−1.0, or a number). **Never tested** — superseded by DOF-off + Balanced. If distance blur ever returns at a lower DLSS mode, this is the next lever (zero rebuild, not in any cache key).
- `LARP_SEND_AS_PREPARED` = 1 (wave-3) — live telemetry: `ms_gained_per_frame 0.27–0.98`, `order_violations=0`.
- `LARP_SHADER_OPT` FAST_FP — vodka's own, on by default. (External "FAST_FP port" was redundant.)
- Launch route always `vodka-launcher.exe` → Play (sets data dirs + env). For env A/B: `A:\GTA\vodka-opt\scripts\run-with.cmd KEY=value`.
- Mod menu: Kerosene v0.11.1-alpha-larp (zip SHA `8e30717a…3d9c`) + ViceHook + xinput1_4.dll loader — confirmed loaded (`mod loaded ViceHook`). Overlay hotkey MUST stay Home (`KeyOverlay=45`).

---

## 2. What worked (verified, keep)

| Change | Proof |
|---|---|
| 30 fps hard lock + DLSS Balanced + FG×2 + Reflex boost | locked 30.0–30.3 fps at 7,000+ draws, `gpu_wait 0.0 ms`, `dropped 0`, presented ~60 |
| `depth_of_field = off` | **fixed "very blurry up ahead"** — user confirmed "looks better now". Boot-log proof: `screen effects left out (… depth_of_field …): the programs they change are translated without them` |
| texture-bias port (`bc041b4`) | running `mode=Auto scale=0.58` since staging; no pop-in regression; user kept it |
| wave-4 #1210 EcoQoS + LATE_MOST 512 (`efd4104`) | `ms_gained_per_frame 0.5–1.1` attributable to early groups; no order violations |
| wave-4 #1276 translator priority (`ab5ea48`) | integrated clean (598 tests green incl. new priority test); no regressions observed |
| tex_lod reset to title console defaults (2/4/8/1/4/8) | fixed "textures take a while to load / trees look warped when going fast" (was over-demanding the streaming pump at our old 1/1/1/1/2); VRAM stayed clean (`no_room=0`) throughout |
| tree_quality high→medium | part of the pop-in fix; trees high never showed a visible win to compensate |
| GI ultra→high, volumetrics ultra→high (user's calls) | bought back ~4-5 fps headroom to reclaim after Quality test; volumetrics is a dead knob (zero visual loss) |
| `motion_blur = off`, `first_person = off` | stable across all sessions |
| shader cache reuse | 18,759 pipelines loaded / **0 rebuilt** after settings edits — no recompile penalty for our workflow |

## 3. What did NOT work (tested & reverted)

| Tried | Result | Action |
|---|---|---|
| DLSS **Quality** (any profile) | broke the 30 floor: 24–26 fps base (twice tested, GI-ultra and reduced profiles) | reverted to Balanced |
| `global_illumination_quality = ultra` | visible win (RTX-50 reports confirm) but ~1–2 fps; with trees high pushed base below floor | reverted to high |
| `tree_quality = high` | texture pop-in + warped trees for seconds while driving fast | reverted to medium |
| our old `tex_lod_scale` tuning (1/1/1/1/2) | starved the streaming pump → pop-in | restored title defaults |
| DLSS Performance as daily mode | distance blur unacceptable at 4K (58% render) even with texture-bias; community VRAM-starvation bug larp#5147 doesn't apply here (`no_room=0`), but perceived softness did | left Balanced |
| `upscaler_sharpening = 0.35` as written | **loader silently rejected** (`0.35 is not a value (default, off, 0.1…1)`) → ran 0.2 | ⚠️ fix pending: use **0.3 or 0.4**, or verify boot log `AMD RCAS … strength=` line |
| `hair_simulation_quality` / `subsurface` / `fur` / `alpha_transmission` knobs for hair bug | **no effect** (confirmed upstream #5822 too) | don't waste restarts on them |
| "RT switch = free fidelity" assumption | RT sun local path = black-block bug; hair halo bug — RT knobs carry correctness risk | locked `rt_local_shadows=low` |

## 4. Open issues / decisions

1. **Hair renders translucent — scalp visible through hair.** Upstream [larpcity/larp#5822](https://github.com/larpcity/larp/issues/5822) (Dec 10, RTX 4090 + 5080 repro; also #3850 white body hair, #2828 square shadows). Reporter-confirmed cause: **RT sun shadow quality** (`rt_directional_shadows`); hair/SSS/fur knobs did nothing. Ours is `high`. Proposed: high→medium A/B (reversible). **NOT YET TESTED.** Note the earlier dilih-stable session on driver 621.01 saw no such halo with high/high — driver/loader matrix unknown here (617.42 + vodka).
2. **Hair bug reporting**: upstream #5822 is open with a member asking for clean repro steps — candidate to add our vodka/24-PR datapoint (offer pending user OK).
3. **Sharpening step correction**: set `upscaler_sharpening = 0.3` (or 0.4) and verify `AMD RCAS … strength=` in boot log. Current file value 0.35 falls back to 0.2.
4. **Silently-invalid keys in settings.ini**: `water_reflection_res_x/y` (1280/640 → use 1024/512 if water quality matters), `tex_lod_scale_objects = 8.0` (loader max 4; title default is 8 — the loader's WARN means the title reads it but loader menu never could). Decide, don't guess: boot-log WARN lines are the source of truth.
5. Deferred backlog: `LARP_SHADER_REPLACE` dilih dxil A/B; x3d RT-counter-strip replacement shaders (−3.25 ms GPU night scene, pending review); Reflex-2 framewarp test lane; Dev Mode.
6. Unmeasured: whether `LARP_MIP_BIAS=auto-soft` beats texture-bias alone if we ever go Performance again.

## 5. Loader gotchas learned (reusable knowledge)

- **Menu writes ≠ boot reality.** F10-menu choices (upscaler_mode, sharpening) have silently not persisted more than once. ALWAYS confirm with boot log: `settings … N of 113 options set: …`, `AMD RCAS … strength=`, `screen effects left out (… depth_of_field …)`.
- **Settings values are validated against discrete menus** (`default, off, 0.1, 0.2, …`); out-of-menu numbers are **ignored with a WARN**, never clamped. Read every boot for `is not a value` lines after edits.
- Start-only knobs (`depth_of_field`, motion-blur-bake equivalents) need a full restart to retranslate shaders; `When::Now` knobs apply live.
- `settings.ini` edits only with the game fully closed; back up first (we keep 10 generations: `.bak-before-*`).
- The loader logs `the title's X` beside each setting at boot — compare against that when someone claims a "default".
- `LARP_DEPTH_OF_FIELD=0` etc. env equivalents exist for start-only screen effects when the file path is unreliable.
- Boot cold-start dips (20 fps for ~1 min while caches warm) are normal — judge steady state, not first minute.

## 6. Verified telemetry snapshot (steady state, final profile)

```
fps 28.9–30.3 (locked) | ms/frame 33.1–34.6 | prep_ms 3.3–7.2 | gpu_wait 0.0 | dropped 0
send-prep: ms_gained_per_frame 0.27–0.98, order_violations 0, unmatched 0
VRAM: 13.8–13.9 / 14.5 GB, free_in_layer_heaps 898 MB, no_room=0, refused=0
pools: Textures ~3,760 | Streamed ~1,400 | RayTracing ~600 | FrameGen 164 | Sharpen 63
FG: status=0x0 presented_each=2 | shader cache 18,759 loaded / 0 rebuilt
```
