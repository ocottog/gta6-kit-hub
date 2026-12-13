# Golden exe — UPDATE 2026-12-13 (evening, wave-4)

**Active golden**: `A:\GTA\vodka-opt\vodka.exe`
- SHA-256 `2c5a6bf5d2ca172a7dbc6abb78c895d3d56c601b60e9df0fe7a74f90f3ae1145` (27,956,224 B)
- = 22-PR wave-3 + texture-bias (bc041b4) + **wave-4**: #1210 (LATE_MOST 512 + EcoQoS throttle-off on lander/relay workers) + #1276 (translator threads above-normal; conflict resolved by hand)
- Branch `w4/verified` @ ab5ea48; larp-gpu 598/0
- Rollback: `vodka.exe.bak-before-wave4` = `00ff3ce428bb9c629b5b62182a5a728b05a49eef10fef2aaf2237b817563a567` (the 22-PR exe)

## Settings change (same evening, game closed, backup .bak-before-gi-ultra-trees)
- global_illumination_quality = ultra  (community-verified visible in v0.7.0; watch: water reflections can vanish at ultra on 5080 per vodka #1224 -> revert to high if so)
- tree_quality = high
- reflection_quality: DO NOT TOUCH (off/on only per nsight trace; live changes crash vodka #931)
- lighting/subsurface ultra = dead knobs (one-step; #1734/#876); trees ultra = no evidence
- #1099 = same as our texture-bias port -> skipped as redundant

