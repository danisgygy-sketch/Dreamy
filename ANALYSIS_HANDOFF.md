# SeaMotion native renderer: analysis handoff (for an external reviewer)

Status date: 2026-11-27. Written to be read without the chat history.
Labels: **PROVEN** = seen on the device (screenshot and/or log). **SOURCE-ONLY** = read in third-party source, not verified here.
**INFERRED** = our reasoning from evidence. **UNVERIFIED** = built but never run on the device. **FAILED** = tried, did not work.

## 1. Goal and constraints

- **Goal:** draw a ship made of normal Minecraft blocks, textured and lit, at an arbitrary floating position in the world, every frame, on Android.
  - Later it must move smoothly (milestones M5 and M6) without moving real blocks.
- **Target:**
  - Minecraft Bedrock 1.26.62.1, Android arm64.
  - Loader: LeviLauncher + Preloader (`preload-native` `.levipack` mods).
  - No symbols: function addresses come from byte signatures, vtables and call-site decoding. All addresses below are RVAs in `libminecraftpe.so` for this exact version.
- **Hard rules from the project owner:**
  - Do not modify SeaShips v0.2.0. It is the separate script add-on that this renderer may later serve.
  - Do not copy third-party code (licences are GPL/AGPL; only facts were taken).
  - Do not distribute `libminecraftpe.so` or memory dumps. This bundle contains neither.
- **Test loop:** the owner installs a `.levipack` on the phone, plays, and sends screenshots plus the probe log.
  - X-9x packages log to `Download/SeaMotion/Exprimental 9xlog.txt`; older packages log to `cube_log_stage10.txt`.
  - Each risky attempt is "journaled" in `attempts.txt`. An attempt that has a start mark but no ok mark is skipped on the next launch, so a crash never repeats.

## 2. Known addresses and layouts (all PROVEN on device unless marked)

| What | RVA / offset | Notes |
|---|---|---|
| LevelRenderer render hook ("RenderLevel") | 0xb7a38a0 | our per-frame entry point; screen context + tessellator taken from here |
| Tessellator::begin | 0xac2a748 | (tess, dbg, primitiveMode, vertexCount, noIndices) |
| Tessellator::color / vertex | 0xac2acfc / 0xac2af98 | |
| Tessellator end (returns mesh via x8) | 0xac2ac08 | |
| Tessellator offset (translate) | 0xac2c9e0 | (tess, x, y, z) |
| MeshHelpers::renderMeshImmediately (untextured overload) | 0xb769fec | (screenCtx, tess, MaterialPtr*, pad[0x58]) |
| "core" draw function called by all overloads | 0xb76a0d0 | game calls always have x0 = 0 |
| renderMeshImmediately overload used by the held-item renderer | 0xb76a4cc | 5 args x0..x4, reached from a BL at 0xa42cb58; calls core from 0xb76a518 |
| BlockTessellator::tessellateInWorld (as called by piston) | 0xaa62d4c | (blockTess, tess, Block*, BlockPos*, x4..x7 copied from a real piston call) |
| MovingBlockActorRenderer vtable slot 3 (render) | 0xaa10718 | piston/moving-block renderer |
| piston renderer +0xB8 | BlockTessellator* | PROVEN equal to the captured tessellateInWorld x0 |
| piston renderer +0xC0 | mAtlasTexture (TexturePtr = 2 shared_ptr) | layout SOURCE-ONLY (LeviLamina headers), offset PROVEN by relation maps |
| piston renderer +0xE0 | mBlockMaterials[22] (MaterialPtr, 16 B each) | slots 0,3,4,5,7..12 non-empty |
| piston draw-lambda body / wrapper | 0xaa10a0c / 0xb766714 | |
| "build moving-block mesh" | 0xaab1fc4 | 1011 instructions, called 2× per piston render, contains begin → tessellateInWorld → end; crashes if inline-hooked |
| per-vertex helper (not a draw) | 0xb76a990 | 24 calls per block |
| Tessellator byte +0x255 | 0 = untextured vertex format, 1 = textured | see 8AH/8AI |

GL facts (PROVEN):
- GL runs on a separate bgfx-like thread.
- Our untextured draw is GL program 48 (attributes a_position, a_color0).
- Terrain programs have a_texcoord0, a_position, a_texcoord1, a_color0.
- The terrain atlas is a 1024×512 texture whose GL id changes every session.

## 3. Timeline of experiments and results

### Milestones done before M4b (all PROVEN)
- **M1:** RenderLevel hook.
- **M2:** wireframe hull following the camera-relative anchor.
- **M3:** coloured solid cubes.
- **M4a:** solid cubes at 60 FPS, ~22 µs per draw.

### M4b, textured blocks
| Stage | Idea | Result |
|---|---|---|
| 7 / 8a–8f | look up materials (terrain_opaque, moving_block…), capture piston renderer, block tessellator, block args | game-tessellated cubes appear but **white**. Material lookup returns non-null for ANY name (negative control), so "FOUND" means nothing |
| 8X | identify our GL draws | wrong hypothesis (tiny draws), retracted |
| **8Y / 8Z** | piggyback: inside the piston's own tessellateInWorld call, call tessellateInWorld 11 more times for our block positions | **PROVEN textured + lit mini-ship**, but only while a piston is moving (it is the piston's mesh) |
| 8AA–8AE | call maps inside the piston render, core arguments, string search | mapped the piston pipeline (table above); no function-name strings in the binary |
| 8AF | GL "learning" (phases on/off) to find our draws, then bind the atlas at GL level | worked partly, but learned keys also matched UI draws → **atlas square on the crosshair, garbled item labels** (FAILED, removed) |
| 8AG | count GL draws | our mesh = program 48 untextured shader, 396 indices for 11 blocks (36 per block) |
| 8AH | byte diff piston tessellator vs ours (small values only) | only flag +0x255 differs (piston 1, ours 0) |
| 8AI / 8AH | set +0x255 = 1 before renderMeshImmediately(2) | renderMeshImmediately(2) no longer consumes the data; the **held-item renderer** draws it later → textured ship **attached to the player's hand**, only while holding a block item. The "M4b achieved" claim was **retracted** |
| 8AJ | backtrace the consumer | core called from 0xb76a518 (overload 0xb76a4cc), caller 0xa42cb5c (held item) |
| 8AK | hook that overload, capture its args, replay them with our tessellator (raw-copied stack args) | nothing visible; **UI textures corrupted** (crosshair, labels, inventory). INFERRED: raw-copied shared_ptr / stack objects |
| 8AL | call overload 0xb76a4cc directly with live objects: world ctx, our tess (+0x255 = 1), piston material, &piston atlas or BedrockTextureData*, zeroed description | **PROVEN: draws in WORLD space at the right place, no UI damage, no crash**; but the blocks look like **see-through glass** (sky/grass visible) |
| 8AM | same, one plank per material slot 0..21 + terrain_opaque | all 12 drawn slots look the same glass → material is not the cause (INFERRED) |
| X-91 | (a) piggyback off; (b) post-detour on overload 0xb76a4cc: after each game call, call it again with live args, changing exactly one arg per variant (G1 all live, G2 world ctx, G3 piston material, G4 piston atlas, G5 zero description); (c) world pass with zero description (F7) | **Key result, PROVEN:** within one frame G1..G5 always look IDENTICAL. Sometimes all oak-textured, sometimes all white, sometimes all tiled item sprites (repeater/piston icons). They stand in the world (not in the hand). Swinging the arm makes them textured for a moment. F7 is textured only while the player holds planks. Side effect: the hook broke hotbar/inventory icons (the overload also draws UI item icons). Hand description x4 contains stack pointers; hand x3 ≠ piston atlas |
| X-92 | full 8-byte word diff of the tessellator (pointers included) and copying the differing words from the piston snapshot before our draw (W1 pointer words, W2 all words, W3 reference) | **FAILED:** all three towers glass. Differences at +0x0..+0xc8 (buffers, empty in the snapshot) and pointer words at +0x190, +0x1b0, +0x1e0, +0x250 did not help |
| X-93 | **UNVERIFIED** (built, never run): GL-level atlas bind only for draws whose index count exactly equals our mesh's (counts chosen from candidates with zero game hits during a 5 s calibration); ship A atlas only, ship B atlas + lightmap | — |

Flicker report (blocks appearing/disappearing):
- INFERRED: it was the 8Y piggyback, which was still active up to 8AM and draws only while a piston moves.
- It was turned off in X-91. The owner did not report flicker afterwards (not explicitly confirmed).

## 4. Current understanding

1. **PROVEN:** geometry is solved. We can build a textured-format mesh of arbitrary blocks with the game's own BlockTessellator and draw it at any world position, every frame, safely, through overload 0xb76a4cc.
2. **PROVEN:** the arguments we pass (screen context, material, texture pointer, description) do not change which texture the draw samples (X-91, G1..G5 identical).
3. **INFERRED (strong):** the sampled texture is whatever the previous GL draw left bound on that sampler unit. This explains:
   - glass (last draw before ours samples a sky/scene/rain-type texture);
   - item sprites (last draw was a flat item icon);
   - oak (last draw was a held block).
4. **PROVEN (X-92):** that leftover state is not stored in the tessellator words.
5. **SOURCE-ONLY:** working PC mods (Lamium, GPL-3) do the same visual task with `mce::Mesh::renderMesh(screen, material, std::variant<monostate, TexturePtr, ClientTexture, ServerTexture>{atlas}, …)` after `Tessellator::end`, plus `ActorShaderManager::setupShaderParameters` for light. The texture is passed as a variant to Mesh::renderMesh, not to MeshHelpers.

## 5. Every suspicion so far (status)

| # | Suspicion | Status |
|---|---|---|
| S1 | Wrong material (white/glass because of material) | **Refuted** for 22 piston slots + terrain_opaque (8AM) and by X-91 G3 |
| S2 | Untextured vertex format (shader without UV) | **Confirmed and fixed** by tess +0x255 = 1 (8AG/8AI) |
| S3 | Texture argument ignored / not bound by overload 0xb76a4cc | **Strongly supported** (X-91 G4 identical to others) |
| S4 | Description (OffscreenCaptureDescription-like) zeroed is wrong | **Refuted as cause** (X-91 G5 identical); also contains stack pointers, cannot be copied |
| S5 | Screen context of hand vs world | **Refuted as cause of texture** (X-91 G2) |
| S6 | Texture comes from leftover GL/bgfx state of the previous draw | **Main hypothesis**, consistent with all observations, not yet directly proven |
| S7 | Leftover state lives in the Tessellator object | **Refuted** (X-92) |
| S8 | Leftover state lives in the render context / bgfx encoder ("current texture" set by the caller before drawing) | Open, likely. Where is it set? Not found |
| S9 | Correct path = Tessellator::end → mce::Mesh, then Mesh::renderMesh(ctx, material, variant{TexturePtr}, …) | Open, SOURCE-ONLY evidence (Lamium). Needs the Android address of Mesh::renderMesh and of the variant layout |
| S10 | Core 0xb76a0d0 x4 object carries texture/state for textured calls (game calls from 0xb76a518 have non-zero x4 "fffffHHH", ours zero) | Open |
| S11 | GL-level bind of the atlas for our own draws only (X-93) | Open, UNVERIFIED; risk: index count collisions (calibration added) |
| S12 | Lighting: even when textured, light may need setupShaderParameters / lightmap | Open (8AH textured case looked lit in the hand pass) |
| S13 | The "glass" look is a scene/refraction or rain texture sampled with low alpha | INFERRED from screenshots (sky and grass visible through, worse in rain) |
| S14 | Flicker = 8Y piggyback | INFERRED, piggyback now off |
| S15 | 1 s hitch when entering a world | Open, not caused by our scans (persists without them) |
| S16 | Crash on leaving to menu and re-entering | Fixed in 8AK by resetting captures on world change, re-entry tested OK in 8AL |

## 6. Questions for the analyst

1. In Bedrock 1.26 (bgfx renderer), how does a textured immediate draw get its texture?
   - Via the material + a texture passed per draw, or via a per-context "current texture" set beforehand?
   - Which function sets it?
2. What is the Android arm64 signature/prologue of `mce::Mesh::renderMesh` (the variant-texture overload) or of the function inside 0xb76a4cc that should forward the texture?
   - Why might the texture argument be ignored?
   - Could the description argument contain a flag that disables per-draw textures?
3. Is there a simpler public, version-stable hook point where the block atlas is guaranteed bound (end of the opaque terrain pass, block-entity pass) at which an extra draw would inherit the atlas?
4. Is X-93 (GL-level exact index-count bind) sound? Can it still mis-bind UI draws?

## 7. Bundle contents

- `ANALYSIS_HANDOFF.md` (this file).
- `M4B_TEXTURED_PATH_RESEARCH.md`: the full lab notebook, stage by stage. Partly in Indonesian; newer sections are in English.
- Other research docs:
  - `ANDROID_WORLDSPACE_RENDER_AUDIT.md`
  - `RENDER_HOOK_FEASIBILITY.md`
  - `NATIVE_API_MATRIX.md`
  - `NATIVE_RENDER_TEST_PLAN.md`
  - `BLOCK_VISUAL_SUPPRESSION_RESEARCH.md`
  - `RESEARCH_PROVENANCE.md`
  - …
- `results/`: device screenshots and logs.
  - Key images: `m4b_stage8y_piggyback_textured.jpg`, `m4b_stage8z_miniship_textured.jpg`, `m4b_stage8ah_miniship_TEXTURED_night.jpg`, `m4b_stage8al_overload_ghost_ships.jpg`, `m4b_x91_*`, `m4b_x92_three_glass_towers.jpg`.
  - The X-91 and X-92 device logs are in `logs/`.
- `render-cube-probe/src`, `CMakeLists.txt`: probe source.
  - Main file `seamotion_cube_probe.cpp`; stage selected by the `PROBE_S12` macro (12 = X-92, 13 = X-93).
  - GL hooks in `gl_texswap.cpp`.
- `dist/`: every package built (`.levipack`; zip with manifest + `.so`), from stage 0 to X-93.
- Not included:
  - `libminecraftpe.so` and memory dumps (owner rule).
  - Third-party source (GPL/AGPL). Referenced projects: Lamium (amatouhake/Lamium), LeviLamina headers, Flarial dll-oss, bedrock-native-modding wiki.
