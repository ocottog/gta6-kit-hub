# Fused lane build recipe — exactly reproducible

Generated 2026-12-13 13:49 from the live tree `A:\GTA\_src-vodka-opt` (HEAD 9334d85).

- Base: skuza-oss/vodka **v0.7.0** = commit `ad61e45734ef790fe2de3f16e425eb566e48fc2d`
- Toolchain: cargo/rustc 1.98.1, dxc 10.0.28000.0 (`C:\Program Files (x86)\Windows Kits\10\bin\10.0.28000.0\x64` on PATH)
- Build: `cargo test -p larp-shader -p larp-gpu` (last: 791 passed / 0 failed) then `cargo build --release -p larp` → `target/release/vodka.exe`
- Staged golden exe: `A:\GTA\vodka-opt\vodka.exe` SHA-256 `911AC0583F9AA79933BE470B2F0E1ECAD13C81E0C7F54D7984FFF75415EA6E29` (27,952,128 B)

## PR stack (21 merged, in order; all on the v0.7.0 base)

Wave 1 (stability/fidelity): #1225 #1246 (sun/ground shadow rounding) · #1285 (water reflections at GI high) · #1296 (mip streaming limits) · #1291 #1294 #1249 #1248 #1270 #1321 (frame-list/submit/heap/RT-counts perf cluster, startup pre-translate, pipeline cache copy skip)
Wave 2 (hitch/latency): #1344 (PostFX scan) · #1329 (skip redundant D3D12 queries) · #1330 (reuse UAV barriers) · #1314 (warm pipeline manifest — kills 34-min cold boots) · #1286 (frame_generation_ui on: HUD out of generated frames)
Wave 3 (LOD): #1111 (lod_scale fine steps)
Wave 4 (CPU-side perf): #1523 (descriptor reuse; CONFLICTED with #1249 — resolution: kept #1249 HeapPassWalk thread-mark guard + adopted #1523 deferred-HeapPassChange API) · #1522 (heapfeed upload reuse) · #1503 (readbacks behind fence) · #1520 (FG plane reuse) · #1441 (VRAM slab reuse) · #1453 (opt-in dark-road speckle DLSS-SR mitigation)

Recipe per PR: `git fetch origin refs/pull/<n>/head:pr-<n>` then `git merge --no-ff pr-<n>`.
After any forced conflict resolution on host.rs/draw.rs: grep for identifiers OUR later merges reference that the taken side deleted (the #1523/#1286 `laid` vec break — cargo test catches it, but only post-commit).
