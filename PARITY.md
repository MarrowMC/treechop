# HT's TreeChop Parity Manifest (`PARITY.md`)

- **Mod ID / Blood package / Repo:** `treechop` (`https://github.com/MarrowMC/treechop`)
- **Minecraft resource namespace:** `treechop`
- **Upstream:** `https://github.com/hammertater/treechop` (MIT, `Copyright (c) 2020 hammertater`)
- **Pinned upstream ref:** branch `1.21.4`, version `0.19.4` (plus `ja_jp` and mono chop sounds), commit `c4b3ea4076a1eec89b6b38aeeed2223843515c0e`
- **Target Minecraft:** `26.4.1` (standalone vanilla, JDK 25 FFM, `com.marrow.mc264`)
- **Audited Marrow snapshot:** `snap-8a9777f1` (`marrow 0.3.6`, `SDK_SCHEMA_HASH = 0xBFABA0E1EF51CD97`)
- **Overall status:** `BLOCKED_ON_CORE` (0 `todo`, 0 stubs, 0 fake drop tables; `v0.0.1` NOT tagged until all `blocked:*` rows reach `done`)

Note on upstream `0.19.4` vs older `0.18.x`: upstream `0.19.2` intentionally removed the separate `felling` toggle, `toggle_felling` keybind, `felling_options` UI row, and `SneakBehavior.INVERT_FELLING` (leaving only unused legacy keys in `lang/*.json`, which are preserved verbatim). All counts below match the exact pinned `0.19.4` source.

## Summary Counts

| Surface | Upstream count | `done` | `blocked` | `n/a` (external loader) |
| --- | ---: | ---: | ---: | ---: |
| 1. Blocks & block-entity state | 1 block (12 sub-features) | 7 | 5 | 0 |
| 2. Items | 0 (no `BlockItem`) | 1 | 0 | 0 |
| 3. Creative tabs | 0 | 1 | 0 | 0 |
| 4. Recipes | 0 | 1 | 0 | 0 |
| 5. Data (tags, loot tables, loot conditions) | 9 tags, 2 loot tables, 2 conditions | 10 | 3 | 0 |
| 6. Entities, effects, fluids, particles | 0 custom (2 vanilla FX sites) | 0 | 2 | 0 |
| 7. GUIs, HUDs, tooltips | 1 screen (2 pages), 1 HUD | 5 | 3 | 0 |
| 8. Keybinds | 3 (all registered; `N` default live) | 0 | 3 | 0 |
| 9. Commands | 1 root (2 subcommands) | 2 | 1 | 0 |
| 10. Config options | 39 common + 10 client (+11 Forge-only) | 47 | 2 | 11 |
| 11. Networking | 1 C2S, 3 S2C | 4 | 0 | 0 |
| 12. Visuals & rendering | 1 dynamic model (392 shapes) | 2 | 2 | 0 |
| 13. Audio | 1 event (7 `.ogg` files) | 2 | 1 | 0 |
| 14. Localization | 6 locales (59 keys each + 4 aliases) | 6 | 0 | 0 |
| 15. Cross-mod interop & vanilla mechanics | 4 built-in handlers + 2 guards + 8 ext | 7 | 2 | 6 |
| 16. Security, conservation & gameplay loop | 14 invariants | 10 | 4 | 0 |

## 1. Blocks and Block-Entity State (1 block)

| Feature | Upstream (`0.19.4`) | Marrow implementation | Status |
| --- | --- | --- | --- |
| Block ID & registration | `treechop:chopped_log` (`ChoppedLogBlock`) | `defs.blood` (`TBL_BLOCK`, `def_id = 0`) | `done` |
| `BlockState` properties | `waterlogged` (bool); `chops`/`shape` in BE | `STATE_WATERLOGGED` + `MBSP` `chops` (`1..7`, 3-bit) + `shape` (56-value enum, 6-bit) = 784 states | `done` |
| Progressive `VoxelShape` | 56 `ChoppedLogShape` x `radius 1..7` (392 AABBs) | `shape.blood` + `MSH2` all 392 `state_key`s (`0..=446`) across `OUTLINE`, `COLLISION`, `RAYCAST` + default | `done` |
| Placement shape & waterlogging | `getPlacementShape` (6-bit `openSides` + 8 fallbacks), `>= 2` water sources in N/E/S/W/UP | `compute_placement_shape`, `should_place_waterlogged` (ignores lava), `MarrowBlock.Waterlogged` | `done` |
| Hardness, blast res, tool, map color, render layer | `strength(2.0F)`, `mineable/axe`, `MapColor.WOOD`, `RenderType.cutout()`, `noOcclusion` | `hardness=2.0`, `blast_res=2.0`, `TOOL_AXE`, `0xFF8F7748`, `RENDER_CUTOUT`, `BLK_SUB_BOX_SHAPE` | `done` |
| Piston immovability | `EntityBlock` (immovable by pistons) | Omits `BLK_TICKLESS` -> `PushReaction.IMMOVEABLE` | `done` |
| Persisted BE state | `Chops`, `Shape`, `OriginalState`, `UnchoppedRadius`, `MaxNumChops`, `SupportFactor` | `ChoppedLogRecord` in `TCSV` v1 `.msav` (stores canonical `original_state_name` string, `f64` `support_factor` fixing upstream `getInt` bug, plus `loot_dropped` and `waterlogged`) | `done` |
| Sound group, instrument, lava ignition | `SoundType.WOOD`, `NoteBlockInstrument.BASS`, `ignitedByLava()` | `BlockSound` merged in Marrow #495 (post-`8a9777f1`); `instrument`/`ignitedByLava`/flammability pending | `blocked:TC-GAP-05` |
| `getDestroyProgress` cap & imitation | `min(0.35f, original.getDestroyProgress(...))` | `MarrowBlock` does not override `getDestroyProgress` | `blocked:TC-GAP-07` |
| `getOcclusionShape` / `isViewBlocking` / `useShapeForLightOcclusion` | `Shapes.empty()` (plus `FaceShape` on solid interior sides for `removeBarkOnInteriorLogs`), `false`, `false` | `noOcclusion()` is set; `MarrowBlock.getOcclusionShape` returns `outlineFor(state)` and lacks per-side interior occlusion | `blocked:TC-GAP-03` |
| `getDrops` (real `originalState` loot) | `Block.getDrops(originalState, ...)` when `dropLootForChoppedBlocks` | Fails closed in Survival (no void, no fake drop) pending `WorldWrite.drop_block_loot` (Pillar E) and passive explosion distinction | `blocked:TC-GAP-02` |
| `BlockImitator` / `getCloneItemStack` | Pick-block returns `originalState`; delegates `stepOn`, `fallOn`, `animateTick`, `getSoundType`, `getLightEmission`, `getFriction`, `getExplosionResistance`, flammability | Pending per-position block imitation / `getCloneItemStack` | `blocked:TC-GAP-12` |

## 2. Items (0)

| Feature | Upstream | Marrow | Status |
| --- | --- | --- | --- |
| No `BlockItem` for `treechop:chopped_log` | 0 items registered | `TBL_ITEM` count = 0 | `done` |

## 3. Creative Tabs (0)

| Feature | Upstream | Marrow | Status |
| --- | --- | --- | --- |
| Creative tabs | 0 | 0 | `done` |

## 4. Recipes (0)

| Feature | Upstream | Marrow | Status |
| --- | --- | --- | --- |
| Recipes | 0 | 0 | `done` |

## 5. Data: Tags, Loot Tables, and Loot Conditions

| Resource | Upstream path | Marrow path (`26.4.1`) | Status |
| --- | --- | --- | --- |
| `treechop:choppables` | `data/treechop/tags/block/choppables.json` | `data/treechop/tags/block/choppables.json` | `done` |
| `treechop:chopped_logs` | `data/treechop/tags/block/chopped_logs.json` | `data/treechop/tags/block/chopped_logs.json` | `done` |
| `treechop:leaves_like` | `data/treechop/tags/block/leaves_like.json` | `data/treechop/tags/block/leaves_like.json` | `done` |
| `minecraft:logs_that_burn` | `data/minecraft/tags/block/logs_that_burn.json` | `data/minecraft/tags/block/logs_that_burn.json` | `done` |
| `minecraft:mineable/axe` | `data/minecraft/tags/block/mineable/axe.json` | `data/minecraft/tags/block/mineable/axe.json` | `done` |
| `c:huge_mushrooms` | `fabric/.../data/c/tags/block/huge_mushrooms.json` | `data/c/tags/block/huge_mushrooms.json` | `done` |
| `c:mushroom_caps` | `fabric/.../data/c/tags/block/mushroom_caps.json` | `data/c/tags/block/mushroom_caps.json` | `done` |
| `c:mushroom_stems` | `fabric/.../data/c/tags/block/mushroom_stems.json` | `data/c/tags/block/mushroom_stems.json` | `done` |
| `carryon:block_blacklist` | `data/carryon/tags/blocks/block_blacklist.json` | `data/carryon/tags/block/block_blacklist.json` (singular `block/`) | `done` |
| `treechop:blocks/chopped_log` loot table | `data/treechop/loot_table/block/chopped_log.json` (empty) | `data/treechop/loot_table/blocks/chopped_log.json` (`{"type":"minecraft:block"}`) | `done` |
| `treechop:chopping/chopped_log` loot table | `data/treechop/loot_table/chopping/chopped_log.json` (empty, `type: treechop:chopping`) | Held back to avoid `26.4.1` parse error until custom `ContextKeySet` / loot-table roll exists | `blocked:TC-GAP-13` |
| `treechop:count_block_chops` condition | `CountBlockChopsLootItemCondition` (`IntRange`) | Pending custom `LootItemConditionType` registration | `blocked:TC-GAP-13` |
| `treechop:tree_felled` condition | `TreeFelledLootItemCondition` | Pending custom `LootItemConditionType` registration | `blocked:TC-GAP-13` |

## 6. Entities, Effects, Fluids, and Particles

| Feature | Upstream | Marrow | Status |
| --- | --- | --- | --- |
| Chop destroy particles | `level.addDestroyBlockEffect(pos, state)` in `ChopUtil.thwack` | Pending `WorldWrite` block-break particle / `levelEvent` | `blocked:TC-GAP-08` |
| Felling break effects | `level.levelEvent(2001, pos, Block.getId(state))` (up to 4 logs every 3rd, up to 5 leaves every 8th with `distSq > 9.0`, lowest Y first) | `EffectCollector` selects exact blocks; host emission pending `levelEvent(2001)` | `blocked:TC-GAP-08` |

## 7. GUIs, HUDs, and Tooltips

| Feature | Upstream | Marrow | Status |
| --- | --- | --- | --- |
| `ClientSettingsScreen` page 1 | `Chopping`, `Sneaking inverts chopping`, `Trees need leaves`, plus `Chop in creative mode` in Creative | `gui.blood` (`kit_vanilla` dark 9-slice, recessed well, beveled `ON`/`OFF`, clean-room padlock when locked) | `done` |
| `ClientSettingsScreen` page 2 | `Chop in creative mode`, `Chopping indicator`, `Feedback messages`, `Tooltips` | `gui.blood` (page `1`/`2` buttons, `Done`, persists client-local prefs via `Save.cfg_set`) | `done` |
| Hover tooltips | Gated by `showTooltips`; localized `.on`/`.off` + sneak tooltip | `kit_vanilla.mc_tooltip_sdk` (fixes upstream's swapped `sneaking_enables_x`/`sneaking_disables_x` ternary; appends red missing-permission line when locked) | `done` |
| `ChopIndicator` visibility & offset | Shown when targeting a choppable proper tree, not spectator, no screen open, `playerWantsToChop`, `canChopWithTool`, offset `(xOffset, yOffset)` | `gui.blood` + `should_show_chop_indicator` + `ClientTreeCache` (also fixes upstream cache miss on unchopped logs; honors `hud.hidden`) | `done` |
| Screen isolation & no ghost screen | Never draws over `PauseScreen`/`ChatScreen`; closes on `Done`/`Escape`/`N` | Session-only `ClientUiState`, cleared on `on_world_load` and `on_shutdown` | `done` |
| `ChopIndicator` inverse blend & left-hand mirror | `RenderType::crosshair` (`ONE_MINUS_DST_COLOR`), mirrors when `HumanoidArm.LEFT`, `Gui.renderCrosshair` tail | Currently renders `Ui.sprite` with 1 px dark drop shadow; `sprite_ex` + `HOOK_HUD_PHASE` in Pillar C2 #499; `PLAYER_FLAG_LEFT_HANDED` + invert blend pending | `blocked:TC-GAP-10` |
| Hotkey feedback chat messages | `§7[HT's TreeChop] §f<field> <value>` (+ `§c(<missing_permissions>)`) via `displayClientMessage` | Formatted in `i18n.blood` (`last_feedback`); delivery awaits `Ui.add_client_message` (Pillar C2 #499) | `blocked:TC-GAP-10` |
| `ClientSettingsScreen.isPauseScreen()` | Returns `true` in singleplayer | `MarrowScreen.isPauseScreen()` is hardcoded `false` | `blocked:TC-GAP-10` |

## 8. Keybinds (3)

| Keybind | Default | Upstream key | Marrow `TBL_KEYBIND` | Status |
| --- | --- | --- | --- | --- |
| `open_settings_overlay` | `N` (`GLFW_KEY_N = 78`) | `treechop.key.open_settings_overlay` | Registered (`key.treechop.open_settings_overlay`); default `KEY_N` works in-game and toggles screen closed; Controls rebinding awaits `Input.keybind_just_pressed` (PR #496) | `blocked:TC-GAP-06` |
| `toggle_chopping` | Unbound (`0`) | `treechop.key.toggle_chopping` | Registered (`key.treechop.toggle_chopping`); polling awaits `Input.keybind_just_pressed` (PR #496) | `blocked:TC-GAP-06` |
| `cycle_sneak_behavior` | Unbound (`0`) | `treechop.key.cycle_sneak_behavior` | Registered (`key.treechop.cycle_sneak_behavior`); polling awaits `Input.keybind_just_pressed` (PR #496) | `blocked:TC-GAP-06` |

(Category `key.category.treechop.keys` = `"HT's TreeChop"` and all 3 `TBL_KEYBIND` registrations are `done` in `defs.blood` and all 6 `lang/*.json` files.)

## 9. Commands (1 root, 2 subcommands)

| Command | Permission | Marrow | Status |
| --- | ---: | --- | --- |
| `/treechop chop <x> <y> <z> <chopCount>` | 2 | `commands.blood` + `on_command_exec` (supports `~` relative coords, `chopCount >= 0`, ignores non-choppable blocks fixing upstream bedrock-break bug) | `done` |
| `/treechop fell <x> <y> <z>` | 2 | `commands.blood` + `on_command_exec` (passes `10000` chops; Creative works live, Survival awaits `TC-GAP-02`) | `done` |
| Brigadier tree & tab-completion | 2 | Pending Pillar C1 `QUERY_CMD_TREE` (currently intercepted via `HOOK_COMMAND_EXEC`) | `blocked:TC-GAP-11` |

## 10. Configuration (39 Common + 10 Client; 11 Forge-only external-mod toggles)

All keys are loaded and range-clamped in `config.blood` with `treechop.` prefix via `marrow.Save.cfg_get` and reloaded in `on_config_reload` (also resetting `ChopCountCache`, fixing upstream's stale static cache):

- **Common (`done`, 38/39):** `mod.enabled` (`true`), `mod.printDebugInfo` (`true`), all 8 `permissions.<field>.canBe<Value>` (`true`), `general.dropLootForChoppedBlocks` (`true`), `general.dropLootOnFirstChop` (`false`, guarded by `TC-GAP-02` at runtime), `treeDetection.maxTreeBlocks` (`1024`, `1..8096`), `maxLeavesBlocks` (`1024`, `1..8096`), `breakOrDecayLeaves` (`DECAY`), `fellCredit` (`NONE`), `ignorePersistentLeaves` (`true`), `maxBreakLeavesDistance` (`7`, `0..16`), `logs.blocks`, `logs.exceptions`, `leaves.blocks`, `leaves.exceptions`, `chopCounting.algorithm` (`LOGARITHMIC`), `rounding` (`NEAREST`), `canRequireMoreChopsThanBlocks` (`false`), `logarithmic.a` (`10.0`, `0..10000`), `linear.chopsPerBlock` (`1.0`, `0..7`), `linear.baseNumChops` (`0.0`, `-10000..10000`), `compatibility.general.choppingRequiresCorrectToolForDrops` (`true`), `preventChoppingOnRightClick` (`false`), `preventChopRecursion` (`true`), `blacklist.blacklistOrWhitelist` (`BLACKLIST`), `blacklist.items` (all 8 defaults), `fakePlayerChopSettings.choppingEnabled` (`false`), `fakePlayerChopSettings.treesMustHaveLeaves` (`true`), `compatibility.trees.hugeMushrooms.{logs,leaves}`, `hugeFungi.{logs,leaves}`, `problematicLeavesTrees.{logs,leaves}`, `leafDecayExceptions`, `compatibility.API.verbose` (`false`).
- **Common (`blocked`, 1/39):** `compatibility.general.choppingRequiresFastBreakingTool` (`false`) is parsed and wired, but exact `tool.getDestroySpeed(state) > 1.0f` for non-`#minecraft:axes` tools awaits `TOOL_CHECK_FAST_TOOL` (`blocked:TC-GAP-07`).
- **Client (`done`, 9/10):** `chopping.{choppingEnabled,sneakBehavior,treesMustHaveLeaves,chopInCreativeMode}`, `visuals.choppingIndicator.{enabled,xOffset,yOffset}`, `settingsScreen.{showFeedbackMessages,showTooltips}`.
- **Client (`blocked`, 1/10):** `visuals.removeBarkOnInteriorLogs` (`true`) is parsed; rendering awaits `blocked:TC-GAP-03`.
- **Forge-only external-mod toggles (`n/a`, 11):** `carryOn`, `projectMMO`, `theOneProbe`, `terraformers`, `multiMine`, `apotheosis`, `silentgear.{enabled,sawChops}`, `tinkersConstruct.{enabled,treeBreakingTools,woodBreakingTools,expandedMultiplier}` (only registered upstream when `platform.uses(ModLoader.FORGE)`; standalone Marrow has no Forge loader shims).

## 11. Networking (1 C2S, 3 S2C)

| Channel | Direction | Max size | Validation | Status |
| --- | --- | ---: | --- | --- |
| `treechop:client_request_settings` | C2S | 12 B | Exact len, version/tag, strict enum bytes (no `% len`), no duplicate fields, `sender_id != 0`, valid UUID, 16 pkt / 20-tick rate limit, server `Permissions` enforcement | `done` |
| `treechop:server_confirm_settings` | S2C | 16 B | Exact len, version/tag, reserved `0`, strict enum bytes | `done` |
| `treechop:server_permissions` | S2C | 4 B | Exact len, version/tag, reserved `0`, 8-bit mask | `done` |
| `treechop:server_update_chops` | S2C | 296 B | Exact len, version/tag, `Remove` (19 B) or `Upsert` with full `chopped_record_is_valid` | `done` |

## 12. Visuals and Rendering

| Feature | Upstream | Marrow | Status |
| --- | --- | --- | --- |
| 392 trimmed-box models & blockstate | `ChoppedLogBakedModel` + `ModelUtil.trimQuad` | `assets/treechop/blockstates/chopped_log.json` + 392 models under `models/block/chopped_log/` with exact trimmed UVs (base texture: vanilla `stripped_oak_log` / `stripped_oak_log_top`) | `done` |
| Stripped-state resolver | `AxeAccessor.STRIPPABLES` + `HugeMushroomHandler` + `stripped_` inference | `stripped_state_candidate` (all 23 vanilla `26.4.1` strippable blocks incl. `pale_oak`, `cherry`, `mangrove`, `crimson`, `warped`, `bamboo_block`, mushroom all-6-false, modded `stripped_`) | `done` |
| Per-position stripped-log material & particle sprite | `FabricChoppedLogBakedModel` / `NeoForgeChoppedLogBakedModel` | Awaits `Gpu.set_block_materials` (Pillar F PR 3) + particle sprite & `axis` rotation support | `blocked:TC-GAP-03` |
| `removeBarkOnInteriorLogs` | Translates stripped neighbor opposite-face quads onto closed interior sides of 2x2+ trunks | Awaits `Gpu.set_block_materials` per-face slot + interior face culling | `blocked:TC-GAP-03` |

## 13. Audio (1 event, 7 `.ogg`)

| Feature | Upstream | Marrow | Status |
| --- | --- | --- | --- |
| `treechop:chop_wood` + 7 mono `.ogg` | `chop_wood1..7.ogg`, subtitle `treechop.subtitles.block_chopped` | `TBL_SOUND` + `assets/treechop/sounds.json` + 7 mono 44.1 kHz Vorbis files | `done` |
| Server-side `thwack` playback | `SoundSource.BLOCKS`, `vol = 0.3`, `pitch = 1.0` | `WorldWrite.play_sound` (`CMD_SERVER_SOUND`, #408) | `done` |
| `SoundType.WOOD` block step/hit/break/fall | `SoundType.WOOD` (and imitated `originalState` sound) | `BlockSound` merged in #495 (post-`8a9777f1`) | `blocked:TC-GAP-05` |

## 14. Localization (6 locales)

| Locale | Upstream keys | `26.4.1` keybind aliases | Status |
| --- | ---: | ---: | --- |
| `en_us.json` | 59 | 4 | `done` |
| `it_it.json` | 59 | 4 | `done` |
| `ja_jp.json` | 59 | 4 | `done` |
| `pt_br.json` | 59 | 4 | `done` |
| `ru_ru.json` | 59 | 4 | `done` |
| `zh_cn.json` | 59 | 4 | `done` |

## 15. Built-in Handlers, Guards, and Cross-Mod Interop

| Feature | Upstream | Marrow | Status |
| --- | --- | --- | --- |
| Default tree detector (`SMART`) | `TreeDetectorBuilder` + `LazyTreeData` | `detect.blood` (`HORIZONTAL_AND_ABOVE`, `-y` heap, `ADJACENTS`, `SMART`) | `done` |
| `HugeMushroomHandler` | `ADJACENTS_AND_BELOW`, dist 5, all-false `PipeBlock` stripped state | `detect.blood` + `matcher.blood` | `done` |
| `HugeFungusHandler` | `ADJACENTS`, dist 6, crimson/warped + wart/shroomlight | `detect.blood` | `done` |
| `ProblematicLeavesTreeHandler` | `ADJACENTS_AND_DIAGONALS`, dist 7, `SHORTEST_PATH` | `detect.blood` | `done` |
| `LeafDecayOverrides` | Breaks listed leaves with player credit, empty tool | `make_leaf_fell_op` (`FellOpKind.LeafExceptionBreak`) | `done` |
| `NoChopOnRightClick` & `NoChopRecursion` | Per-player same-tick guards | `hooks.blood` (`PlayerTickStamp`) | `done` |
| `CarryOn` block blacklist tag | `carryon:block_blacklist` | `data/carryon/tags/block/block_blacklist.json` | `done` |
| `ModMenu` config-screen entrypoint | `compat/ModMenu.java` | Pending Marrow Mods-menu config entrypoint (`modmenu.md` / `GAP-7b`) | `blocked:TC-GAP-10` |
| `TheOneProbe` / `Jade` / `WTHIT` tree info | `WailaUtil` (`x/y chops`, `Chopped <name>`, block counts) | `TreeInfoSummary` helper ready in `chop.blood`; cross-mod probe API awaits `theoneprobe` interop | `blocked:TC-GAP-12` |
| `ProjectMMO`, `SilentGear`, `TinkersConstruct`, `MultiMine`, `Apotheosis`, `Terraformers` | Forge/Fabric third-party mods | Not on Marrow; no Forge/Fabric shims | `n/a` |

## 16. Core Gameplay Loop, Security, and Conservation Invariants

| Invariant | Status |
| --- | --- |
| Intercept & cancel breaking `treechop:chopped_log` (progressive `1..7` + Creative fell) | `done` |
| Intercept & cancel breaking **vanilla** logs (`oak_log`, `birch_log`, etc.) | `blocked:TC-GAP-01` |
| Client-side break prediction veto (`MultiPlayerGameMode.destroyBlock`, no air flicker) | `blocked:TC-GAP-09` |
| Tool durability wear on every chop (`tool.mineBlock` / `hurtAndBreak`, Unbreaking-aware) | `blocked:TC-GAP-04` |
| Real loot-table drops on Survival fell / `dropLootOnFirstChop` / `chopped_log` break (Fortune, Silk Touch, `BLOCK_DROPS`, `fellCredit`, `DECAY`) | `blocked:TC-GAP-02` |
| Strict conservation (`<= N` logs, exact `N` when `dropLootForChoppedBlocks && !creative`, `loot_dropped` prevents `dropLootOnFirstChop` dupe) | `done` |
| Chop spilling onto adjacent logs & skipping horizontally-surrounded 3x3 interior logs | `done` |
| Neighboring-tree separation (`SMART` `DISTANCE`) & player log-house protection (`persistent=true`) | `done` |
| Strict BFS caps (`maxTreeBlocks`, `maxLeavesBlocks`, `max_probes`) verified on 10,000-log forest | `done` |
| Bounded per-tick felling queue (`256` ops/tick, no 64 KiB `CmdRing` overflow, stale-block `expected_state_id` guard) | `done` |
| Server-authoritative `NetC2s` (no client-sent block lists, permission lock, rate limit, fail-closed) | `done` |
| Fail-closed `TCSV` v1 save/load (CRC-32, truncation/corruption/NaN/self-ref/duplicate rejection) + passive removal cleanup | `done` |
| Bounded ReDoS-safe regex matcher (`4096` steps, depth `16`) | `done` |
| `@budget(max_heap_allocs: 0)` on detection, chop planning, math, shapes, regex, settings, codecs, and layout | `done` |

## Upstream Bugs Intentionally Fixed

1. **`dropLootOnFirstChop` double-drop:** Upstream `ChoppedLogBlock.chop` dropped `originalState` on first chop without checking `dropLootForChoppedBlocks` or preventing `getDrops` from dropping a second time on break/fell. This port enforces `dropLootForChoppedBlocks && dropLootOnFirstChop` and records `loot_dropped: bool` (persisted in `TCSV` v1) so a log never drops twice.
2. **`SupportFactor` save/load type mismatch:** Upstream `saveAdditional` wrote `putDouble` while `loadAdditional` called `getInt`. This port persists exact IEEE-754 `f64` bits and canonical `original_state_name` strings (instead of fragile numeric `Block.getId`).
3. **`ChopCounting` stale cache on reload:** Upstream cached `rounder`, `algorithm`, and `canRequireMoreChopsThanBlocks` in `static final` fields. This port resets `ChopCountCache` on every `on_config_reload`.
4. **`ServerCommands` non-choppable block destruction:** Upstream treated `!ChopUtil.chop(...)` as `felled`, calling `harvestBlock` on non-choppable blocks like bedrock. This port only removes blocks when `execute_chop` returns `.Felled`.
5. **`TreeCache` unchopped-log miss:** Upstream required `entity instanceof ChoppedLogBlock.MyEntity` for a cache hit, missing on every unchopped log. `ClientTreeCache` hits for both chopped and unchopped logs and invalidates on `WorldRead.block_changes`, store epoch, and config/settings changes.
6. **`ClientSettingsScreen` sneak tooltip polarity:** Upstream swapped `sneaking_enables_x` and `sneaking_disables_x`. This port shows `"Sneak to disable Chopping"` when chopping is `ON` and `"Sneak to enable Chopping"` when `OFF`.
7. **`ClientRequestSettingsPacket` / `ConfirmedSetting` enum decoding:** Upstream used `readByte() % values.length` (could throw on negative signed byte or silently alias invalid bytes) and `SettingsField.values()[readByte()]` (unbounded). This port strictly rejects any out-of-range byte.
8. **`shouldPlaceAsWaterlogged` fluid check:** Upstream checked `FluidState.isSource()` without checking water, so 2 adjacent lava sources could waterlog a log. This port checks `BLOCK_FLUID_WATER && BLOCK_FLUID_SOURCE`.
