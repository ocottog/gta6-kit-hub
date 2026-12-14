# GTA6 Vodka-Opt — Golden Reference (Personal Kit Hub)

**This is the known-good baseline. If anything ever breaks, this is what "correct" looks like — restore from here, never guess.**

> 🌐 **Community preset published:** [`community-presets/`](community-presets/README.md) — our full tested `settings.ini` + reasoning (RTX 5080 / 7950X3D, 30 fps lock, fidelity-first) for anyone running **official vodka**. Includes the loader gotchas (DOF off, rt_local_shadows=low, legal water_reflection values, discrete-menu validation traps).

Personal reference. No game files, no binaries committed (they live on `A:` — hashes below are the identity).

- Machine: RTX 5080 16 GB (driver 617.42) · Ryzen 9 7950X3D · 32 GB DDR5-6000 · Win11 Pro 26300 · game `A:\GTA\GTA6.Xbox.v1.0.2.1-CYBERLEEK\game_scarlett_master.exe` (Xbox Series dump)
- Baseline date: 2026-12-13 (verified in play: night scenes clean, steady ~60 presented with 30 fps lock + FG 2x, VRAM inside budget, no crashes)
- How to launch: **`A:\GTA\vodka-opt\vodka-launcher.exe` → Play** (never double-click vodka.exe — the launcher sets game/data dirs + LARP_* env). No installer — the launcher we already have is the runner.

## Golden exe identity (SHA-256)

> **⚠ SUPERSEDED (2026-12-13 night).** The golden exe is now the **24-PR wave-4 build**
> `2c5a6bf5d2ca172a7dbc6abb78c895d3d56c601b60e9df0fe7a74f90f3ae1145` (HEAD `ab5ea48` on `w4/verified`).
> Current tuning + full field report: **`reference/field-report-20261213.md`** and `reference/wave4-update-20261213.md`.
> Golden `settings.ini` in this repo = the live working profile (SHA `4af8eeae…f3e8b4`).

| File | SHA-256 | Bytes |
|---|---|---|
| `vodka.exe` | `00ff3ce428bb9c629b5b62182a5a728b05a49eef10fef2aaf2237b817563a567` | 27,956,224 |
| `vodka-launcher.exe` | `d539a1e0463a95aaceecea6b4ad57605c433e1046c82a8a266ae554adf355cd2` | 15,318,528 |
| `dxgi.dll` | `0cee63f9c9f13f3ac909c5b4903f4dbb4b719a7ab3b4f13b0deaf83c814b94f7` | 5,592,064 |
| `xinput1_4.dll` | `40aa36f965a753429716f4a5ebe98b74e1dbcbc49e5c87528a86412bc851c19e` | 173,056 |
| `ReShade.ini` | `5d15b1ddafd9e3e6f112369626a40745851c20e834687ac3198eab87a08b1549` | 8,865 |
| `dlss5-nr.addon64` | `635d0d0afaa8ee49855822a85ff2e91c1683f9b46d40ec3f9509e2774f4c650b` | 22,713,344 |
| `dlss5-nr.build.json` | `b6f00c7fd055ae86f508ebf7d3ee46b18221fd705b8fecc1b66dfc982ca1f32c` | 107 |
| `shader-replace/` | (dir) | 163 files |
| `mods/` | (dir) | 240 files |
| `streamline/` | (dir) | 10 files |
| `dlss/` | (dir) | 3 files |

### Rollback chain (in `A:\GTA\vodka-opt\`)

| Exe | Meaning | SHA-256 |
|---|---|---|
| `vodka.exe.bak-before-wave4` | 22-PR (texture-bias build, pre wave-4) | `00ff3ce428bb9c629b5b62182a5a728b05a49eef10fef2aaf2237b817563a567` |
| `vodka.exe.bak-21pr-wave3` | 21-PR fused + wave-3 (pre texture-bias) | `911ac0583f9aa79933be470b2f0e1ecad13c81e0c7f54d7984fff75415ea6e29` |
| `vodka.exe.bak-21pr` | 21-PR fused (pre wave-3) | `915f952e685ae4b71eb3e38ffc4db2536edab431dfec63475d9d23e131e526d4` |
| `vodka.exe.bak-15pr` | 15-PR (LOD wave) | `b437115eb0c4325338229b153f877ab6193b94f18ef2387329de4e27bf8895f3` |
| `vodka.exe.bak-10pr` | original 10-PR fused | `4b56a00e87d2e175f8d0d6f339a887847a8c1a3950c411b7df49a0aa720d5516` |

Official untouched rollback: `A:\GTA\vodka\` (vodka.exe `F2B06D8BCC588EC130666E1B19244B726EBD2D172A4820AAA7F4288450E1C41D`). If the fused lane ever won't boot: point launcher Game tab at `A:\GTA\vodka\vodka.exe`.

## Post-21-PR additions (2026-12-13 afternoon)
- **LARP_TEXTURE_BIAS port** (commit bc041b4; from larp-x3d cc35bc3 <- larp-frontier 6d88d32+7fef5b8, GPL-3.0): the title's
  upscaler secondary LOD bias (sampler word 12) now reaches the host samplers, eased by render scale — DLAA 0, Quality
  0.58, Balanced 0.79, Performance 1.0, Ultra-Performance 1.25. ON by default (auto). To disable: set Windows user env
  `LARP_TEXTURE_BIAS=off` (launcher passes user LARP_* vars through to the game), restart launcher. A/B: blurry fine
  textures (fabric/weaves/grilles) vs the `.bak-21pr-wave3` exe.
- **dormant `memguard` module** staged (larp-x3d facf5d4) — wired when this tree grows the give-back features; no effect now.
- Verified: larp-gpu 597 / larp-shader 182 unit tests green (incl. the 3 new sampler::tests); release build clean; two
  pre-existing asphalt.rs warnings are baseline (clean tree count identical).
