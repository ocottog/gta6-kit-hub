# Known-good behaviour & landmines (verified 2026-12-13)

## Verified clean (do not "fix" these)
- Night black rectangles: **fixed by `rt_local_shadows = low`** (bisect-confirmed; tiled RT local-shadow path is the upstream bug — vodka #1183/#740/#1431 open, validation posts made by us on 2026-12-13). NEVER raise it above low at night.
- VRAM: `no_room=0`, `refused=0`, card ~12.9/14.1 GB (post tier-1 fixes: mip_bias 0, water 1280x640, #1441 slab reuse). If no_room climbs again: check texture_streaming/water_res first.
- Perf: 30 fps cap (settings.ini `frame_rate = 30`) + FG 2x -> steady ~60 presented; base floor target 30.
- NR: Lecram standalone `dlss5-nr` (F6 toggle). Built-in RR stays OFF. User ruled NR out of the block bug.
- Kerosene mod menu F4 (ViceHook host loaded by vodka's own mods loader — do not add a foreign loader). ReShade overlay on **Home** (KeyOverlay=45, mod menu hooks it).
- Boot echo: loader only echoes keys in its table (tex_lod_scale_slod2 quirk) — raw-offset writes still land.

## Dead-but-free knobs (from the community trace post; keep as-is, no cost)
particle_quality=ultra, volumetrics_lighting_quality=ultra, texture_streaming_quality=ultra, shadow_soft_shadows=high, bvh/local_shadow_quality legacy raster (replaced by RT path), max_tex_upgrades_per_frame=40 (game clamps ~10), keptMipsMb=1024 (upper bound; loader keeps what streaming wants).

## Cost-centers that are PAID ON PURPOSE
rt_directional_shadows=high (RT sun), water_reflection_ssr=on + 1280x640, GI high, FG x2, DLSS 4K Performance.

## Rollback ladder (fastest first)
1. settings.ini backups in `data/7952987A/`: `.bak-before-tree-tuning`, `.bak-before-30fps-lock`, `.bak-before-local-shadow-probe`, `.bak-before-tier12`, `.bak-before-lod-tuning` — copy the closest, game CLOSED.
2. launcher-config: `launcher-config.json.bak-before-tier12` / `.bak-before-opt-lane`.
3. exe: `vodka.exe.bak-21pr` (wave-4) → `.bak-16pr` → `.bak-15pr` → `.bak-10pr`, or official `A:\GTA\vodka\`.
4. Kerosene: delete `A:\GTA\vodka-opt\mods\` + `xinput1_4.dll`.
5. Nuclear: official vodka lane (untouched).

## Rules learned the hard way
- NEVER edit settings.ini with the game/launcher open (launcher clobbers on Play).
- The "16 dead settings" list lived only in the post's infographic (never in the pasted text) — names unrecoverable; do not invent them.
- #1167 does not exist (gh 404). DeepSeek outputs (knobs/PRs) must be grep/gh-verified before use (caught 2 hallucinated knobs, 1 fake PR).
- gh issue asset upload via API fails "Bad Size" — attach screenshots via `gh issue comment --attachment` or user's browser.
