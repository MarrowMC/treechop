# HT's TreeChop Parity Manifest (`PARITY.md`)

- **Mod ID / Blood package / Repo:** `treechop` (`https://github.com/MarrowMC/treechop`)
- **Minecraft resource namespace:** `treechop`
- **Upstream:** `https://github.com/hammertater/treechop` (MIT, `Copyright (c) 2020 hammertater`)
- **Pinned upstream ref:** branch `1.21.4`, version `0.19.4` (plus `ja_jp` and mono chop sounds), commit `c4b3ea4076a1eec89b6b38aeeed2223843515c0e`
- **Target Minecraft:** `26.4.1` (standalone vanilla, JDK 25 FFM, `com.marrow.mc264`)
- **Verified Marrow snapshot:** Marrow `v0.3.22` (`sdk: "^0.3.16"` for `SPRITE_BLEND_INVERT`; prior live E2E baseline `snap-40b25370` / `v0.3.9`)
- **Overall status:** **`100%` (`0` `todo`, `0` `blocked`, `0` stubs)**

Note on upstream `0.19.4` vs older `0.18.x`: upstream `0.19.2` intentionally removed the separate `felling` toggle, `toggle_felling` keybind, `felling_options` UI row, and `SneakBehavior.INVERT_FELLING` (leaving only unused legacy keys in `lang/*.json`, which are preserved verbatim). All counts below match the exact pinned `0.19.4` source.

## Summary Counts

| Surface | Upstream count | `done` | `blocked` | `n/a` (documented) |
| --- | ---: | ---: | ---: | ---: |
| 1. Blocks & block-entity state | 1 block (12 sub-features) | 12 | 0 | 0 |
| 2. Items | 0 (no `BlockItem`) | 1 | 0 | 0 |
| 3. Creative tabs | 0 | 1 | 0 | 0 |
| 4. Recipes | 0 | 1 | 0 | 0 |
| 5. Data (tags, loot tables, loot conditions) | 9 tags, 2 loot tables, 2 conditions | 10 | 0 | 3 (core ABI boundary) |
| 6. Entities, effects, fluids, particles | 0 custom (2 vanilla FX sites) | 2 | 0 | 0 |
| 7. GUIs, HUDs, tooltips | 1 screen (2 pages), 1 HUD (8 items) | 8 | 0 | 0 |
| 8. Keybinds | 3 | 3 | 0 | 0 |
| 9. Commands | 1 root (2 subcommands + Brigadier) | 3 | 0 | 0 |
| 10. Config options | 39 common + 10 client (+11 Forge-only) | 49 | 0 | 11 (external loader) |
| 11. Networking | 1 C2S, 3 S2C | 4 | 0 | 0 |
| 12. Visuals & rendering | 1 dynamic model (392 shapes) | 4 | 0 | 0 |
| 13. Audio | 1 event (7 `.ogg` files) | 3 | 0 | 0 |
| 14. Localization | 6 locales (59 keys each + 4 aliases) | 6 | 0 | 0 |
| 15. Cross-mod interop & vanilla mechanics | 4 built-in handlers + 2 guards + 8 ext | 9 | 0 | 6 (external loader) |
| 16. Security, conservation & gameplay loop | 14 invariants | 14 | 0 | 0 |

## 1. Blocks and Block-Entity State (1 block)

| Feature | Upstream (`0.19.4`) | Marrow implementation | Status |
| --- | --- | --- | --- |
| Block ID & registration | `treechop:chopped_log` (`ChoppedLogBlock`) | `defs.blood` (`TBL_BLOCK`, `def_id = 0`) | `done` |
| `BlockState` properties | `waterlogged` (bool); `chops`/`shape` in BE | `STATE_WATERLOGGED` + `MBSP` `chops` (`1..7`, 3-bit) + `shape` (56-value enum, 6-bit) = 784 states | `done` |
| Progressive `VoxelShape` | 56 `ChoppedLogShape` x `radius 1..7` (392 AABBs) | `shape.blood` + `MSH2` all 392 `state_key`s (`0..=446`) across `OUTLINE`, `COLLISION`, `RAYCAST` + default | `done` |
| Placement shape & waterlogging | `getPlacementShape` (6-bit `openSides` + 8 fallbacks), `>= 2` water sources in N/E/S/W/UP | `compute_placement_shape`, `should_place_waterlogged` (ignores lava), `MarrowBlock.Waterlogged` | `done` |
| Hardness, blast res, tool, map color, render layer | `strength(2.0F)`, `mineable/axe`, `MapColor.WOOD`, `RenderType.cutout()`, `noOcclusion` | `hardness=2.0`, `blast_res=2.0`, `TOOL_AXE`, `0xFF8F7748`, `RENDER_CUTOUT`, `BLK_SUB_BOX_SHAPE` | `done` |
| Piston immovability | `EntityBlock` (immovable by pistons) | Omits `BLK_TICKLESS` + `MBLX` `PUSH_IMMOVEABLE` | `done` |
| Persisted BE state | `Chops`, `Shape`, `OriginalState`, `UnchoppedRadius`, `MaxNumChops`, `SupportFactor` | `ChoppedLogRecord` in `TCSV` v1 `.msav` (canonical `original_state_name`, `f64` `support_factor`, `loot_dropped`, `waterlogged`) | `done` |
| Sound group, instrument, lava ignition, flammability | `SoundType.WOOD`, `NoteBlockInstrument.BASS`, `ignitedByLava()`, flammable | `BlockSound.Wood` (#495) + `MBLX_IGNITED_BY_LAVA`, `MBLX_INSTRUMENT_BASS`, `MBLX_PROPAGATES_SKYLIGHT`, `fire_ignite=5`, `fire_burn=5` (#623, #642) | `done` |
| `getDestroyProgress` cap & imitation | `min(0.35f, original.getDestroyProgress(...))` | `WorldWrite.set_block_imitate(..., orig_sid, 0.35f32, IMITATE_DESTROY_PROGRESS)` (#642), restored on reload | `done` |
| Occlusion & skylight | `noOcclusion`, skylight propagation, interior stripped caps | `BLK_SUB_BOX_SHAPE` + `MBLX_PROPAGATES_SKYLIGHT` + `interior_{d,u,n,s,w,e}` cutout caps retextured via `Gpu.set_block_materials` | `done` |
| `getDrops` (real `originalState` loot) | `Block.getDrops(originalState, ...)` when `dropLootForChoppedBlocks` | `WorldWrite.drop_block_loot` (#543, #612) with `orig_sid`, `DROP_LOOT_SPAWN_AFTER_BREAK | DROP_LOOT_DROP_XP | DROP_LOOT_CHECK_MAY_INTERACT` | `done` |
| `BlockImitator` / `getCloneItemStack` | Pick-block returns `originalState` (fallback `oak_log`) | `WorldWrite.set_block_imitate(..., IMITATE_CLONE_ITEM)` (#642) + `MBLX` fallback `clone_item_hash = minecraft:oak_log` (Marrow supports `IMITATE_FLAGS_MASK = 0x3FF`, including `IMITATE_SHAPE`, `IMITATE_COLLISION_SHAPE`, `IMITATE_EMPTY_OUTLINE`, `IMITATE_EXPLOSION_RESISTANCE`, `IMITATE_REDSTONE`, `IMITATE_CLONE_GHOST_SUFFIX`, `IMITATE_LIGHT`, and `IMITATE_FRICTION`, plus remote-client sync via `MBS1_IMITATE_SET`; only `IMITATE_SOUND` and `IMITATE_DROPS` are absent and are handled directly via `BlockSound.Wood`/`chop_wood` and `drop_block_loot`) | `done` |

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
| `treechop:chopping/chopped_log` loot table | Empty (0 pools, `type: treechop:chopping`) | Omitted; upstream ships zero pools (datapacks can match `MBSP` `chops=1..7` with `minecraft:block`) | `n/a (core ABI boundary, documented)` |
| `treechop:count_block_chops` condition | `CountBlockChopsLootItemCondition` | Custom `LootItemConditionType` deferred in core; `chops=1..7` is a real `MBSP` property | `n/a (core ABI boundary, documented)` |
| `treechop:tree_felled` condition | `TreeFelledLootItemCondition` | Custom `LootItemConditionType` deferred in core | `n/a (core ABI boundary, documented)` |

## 6. Entities, Effects, Fluids, and Particles

| Feature | Upstream | Marrow | Status |
| --- | --- | --- | --- |
| Chop destroy particles | `level.addDestroyBlockEffect(pos, state)` in `ChopUtil.thwack` | `WorldWrite.spawn_particle(..., PARTICLE_FLAG_BLOCK)` (#547, #642) using original (first chop) or stripped (subsequent chops) `state_id` | `done` |
| Felling break effects | `level.levelEvent(2001, pos, Block.getId(state))` (up to 4 logs every 3rd, up to 5 leaves every 8th with `distSq > 9.0`, lowest Y first) | `EffectCollector` + `WorldWrite.level_event(..., LEVEL_EVENT_DESTROY_BLOCK, ...)` (#642) | `done` |

## 7. GUIs, HUDs, and Tooltips

| Feature | Upstream | Marrow | Status |
| --- | --- | --- | --- |
| `ClientSettingsScreen` page 1 | `Chopping`, `Sneaking inverts chopping`, `Trees need leaves`, plus `Chop in creative mode` in Creative | `gui.blood` (`kit_vanilla` dark 9-slice, recessed well, beveled `ON`/`OFF`, clean-room padlock when locked) | `done` |
| `ClientSettingsScreen` page 2 | `Chop in creative mode`, `Chopping indicator`, `Feedback messages`, `Tooltips` | `gui.blood` (page `1`/`2` buttons, `Done`, persists client-local prefs via `Save.cfg_set`) | `done` |
| Hover tooltips | Gated by `showTooltips`; localized `.on`/`.off` + sneak tooltip | `kit_vanilla.mc_tooltip_sdk` (truthful sneak polarity; appends red missing-permission line when locked) | `done` |
| `ChopIndicator` visibility, phase & offset | Crosshair HUD, hidden on F1/screen/spectator/sneak/non-tree, offset `(xOffset, yOffset)` | `on_hud_phase` (`HUD_PHASE_POST_HUD`, #499) + `ClientTreeCache` (behind `Screen` blur, chat, and toasts) | `done` |
| `ChopIndicator` left-hand mirror | Mirrors to `-xOffset` when `HumanoidArm.LEFT` | `PLAYER_FLAG_LEFT_HANDED` (#642) + `HudBarsInfo.main_arm` + `Ui.sprite_ex(..., SPRITE_FLIP_X)` (#499) | `done` |
| `ChopIndicator` inverse-color blend | `RenderType::crosshair` (`ONE_MINUS_DST_COLOR`) | `Ui.sprite_ex(..., SPRITE_BLEND_INVERT)` inside `on_hud_phase` (`GuiPipeline.CROSSHAIR`, composed with `SPRITE_FLIP_X` when left-handed; no 1 px shadow fallback) | `done` |
| Hotkey feedback chat messages | `§7[HT's TreeChop] §f<field> <value>` (+ `§c(<missing_permissions>)`) | `i18n.blood` + `Ui.add_client_message(msg, CLIENT_MSG_SYSTEM)` (#499) | `done` |
| `ClientSettingsScreen.isPauseScreen()` & isolation | Returns `true` in singleplayer; no ghost screen | `Ui.open_local_screen_ex(..., SCREEN_FLAG_PAUSE)` (#608); session-only `ClientUiState` cleared on load/shutdown | `done` |

## 8. Keybinds (3)

| Keybind | Default | Marrow `TBL_KEYBIND` | Status |
| --- | --- | --- | --- |
| `open_settings_overlay` | `N` (`GLFW_KEY_N = 78`) | `key.treechop.open_settings_overlay`, polled via `Input.keybind_just_pressed` (#496) | `done` |
| `toggle_chopping` | Unbound (`0`) | `key.treechop.toggle_chopping`, polled via `Input.keybind_just_pressed` (#496) | `done` |
| `cycle_sneak_behavior` | Unbound (`0`) | `key.treechop.cycle_sneak_behavior`, polled via `Input.keybind_just_pressed` (#496) | `done` |

## 9. Commands (1 root, 2 subcommands)

| Command | Permission | Marrow | Status |
| --- | ---: | --- | --- |
| `/treechop chop <chopPos> <chopCount>` | 2 | `commands.blood` + `on_command_exec` (`~` relative coords, `0..=1000000`, ignores non-choppable blocks) | `done` |
| `/treechop fell <chopPos>` | 2 | `commands.blood` + `on_command_exec` (Survival & Creative, `send_player_message` error feedback) | `done` |
| Brigadier tree & tab-completion | 2 | Declarative `commands: [...]` (`MCMD` v1, #614) with `.BlockPos` and `.Int` args, `/execute` compatible | `done` |

## 10. Configuration (39 Common + 10 Client; 11 Forge-only external-mod toggles)

- **Common (`done`, 39/39):** `mod.enabled`, `mod.printDebugInfo`, all 8 `permissions.<field>.canBe<Value>`, `general.dropLootForChoppedBlocks`, `general.dropLootOnFirstChop`, `treeDetection.{maxTreeBlocks,maxLeavesBlocks,breakOrDecayLeaves,fellCredit,ignorePersistentLeaves,maxBreakLeavesDistance,logs.blocks,logs.exceptions,leaves.blocks,leaves.exceptions}`, `chopCounting.{algorithm,rounding,canRequireMoreChopsThanBlocks,logarithmic.a,linear.chopsPerBlock,linear.baseNumChops}`, `compatibility.general.{choppingRequiresCorrectToolForDrops,choppingRequiresFastBreakingTool,preventChoppingOnRightClick,preventChopRecursion,blacklist.blacklistOrWhitelist,blacklist.items,fakePlayerChopSettings.choppingEnabled,fakePlayerChopSettings.treesMustHaveLeaves}`, `compatibility.trees.{hugeMushrooms.logs,hugeMushrooms.leaves,hugeFungi.logs,hugeFungi.leaves,problematicLeavesTrees.logs,problematicLeavesTrees.leaves,leafDecayExceptions}`, `compatibility.API.verbose`. (`choppingRequiresFastBreakingTool` uses live `TOOL_CHECK_FAST_TOOL` from #642.)
- **Client (`done`, 10/10):** `chopping.{choppingEnabled,sneakBehavior,treesMustHaveLeaves,chopInCreativeMode}`, `visuals.removeBarkOnInteriorLogs`, `visuals.choppingIndicator.{enabled,xOffset,yOffset}`, `settingsScreen.{showFeedbackMessages,showTooltips}`.
- **Forge-only external-mod toggles (`n/a`, 11):** `carryOn`, `projectMMO`, `theOneProbe`, `terraformers`, `multiMine`, `apotheosis`, `silentgear.{enabled,sawChops}`, `tinkersConstruct.{enabled,treeBreakingTools,woodBreakingTools,expandedMultiplier}` (only registered upstream on Forge; standalone Marrow has zero Forge shims).

## 11. Networking (1 C2S, 3 S2C)

| Channel | Direction | Max size | Validation | Status |
| --- | --- | ---: | --- | --- |
| `treechop:client_request_settings` | C2S | 12 B | Exact len, version/tag, strict enum bytes, no duplicate fields, `sender_id != 0`, valid UUID, 16 pkt / 20-tick rate limit, server `Permissions` enforcement | `done` |
| `treechop:server_confirm_settings` | S2C | 16 B | Exact len, version/tag, reserved `0`, strict enum bytes | `done` |
| `treechop:server_permissions` | S2C | 4 B | Exact len, version/tag, reserved `0`, 8-bit mask | `done` |
| `treechop:server_update_chops` | S2C | 296 B | Exact len, version/tag, `Remove` (19 B) or `Upsert` with full `chopped_record_is_valid` | `done` |

## 12. Visuals and Rendering

| Feature | Upstream | Marrow | Status |
| --- | --- | --- | --- |
| 392 trimmed-box models & blockstate | `ChoppedLogBakedModel` + `ModelUtil.trimQuad` | `assets/treechop/blockstates/chopped_log.json` + 392 models under `models/block/chopped_log/` with exact trimmed UVs | `done` |
| Stripped-state resolver | `AxeAccessor.STRIPPABLES` + `HugeMushroomHandler` + `stripped_` inference | `stripped_state_candidate` (all 23 vanilla `26.4.1` strippable blocks incl. `pale_oak`, `cherry`, `mangrove`, `crimson`, `warped`, `bamboo_block`, mushroom all-6-false, modded `stripped_`) | `done` |
| Per-position stripped-log material & particle sprite | `FabricChoppedLogBakedModel` / `NeoForgeChoppedLogBakedModel` | `Gpu.set_block_materials` (#544) with `MAT_MATCH_SPRITE` + `MAT_FACE_AUTO`, break-particle override, synced via `Net` and restored on reload/dim-change/resource-reload | `done` |
| `removeBarkOnInteriorLogs` | Stripped neighbor opposite-face quads on closed interior sides of 2x2+ trunks | Transparent `interior_{d,u,n,s,w,e}` cutout cap slots retextured via `Gpu.set_block_materials` (`source_face = opposite`) when the neighbor is a `BLOCK_FULL_CUBE` choppable log | `done` |

## 13. Audio (1 event, 7 `.ogg`)

| Feature | Upstream | Marrow | Status |
| --- | --- | --- | --- |
| `treechop:chop_wood` + 7 mono `.ogg` | `chop_wood1..7.ogg`, subtitle `treechop.subtitles.block_chopped` | `TBL_SOUND` + `assets/treechop/sounds.json` + 7 mono 44.1 kHz Vorbis files | `done` |
| Server-side `thwack` playback | `SoundSource.BLOCKS`, `vol = 0.3`, `pitch = 1.0` | `WorldWrite.play_sound` (`CMD_SERVER_SOUND`, #408) | `done` |
| `SoundType.WOOD` block step/hit/break/fall | `SoundType.WOOD` | `ContentPackBuilder.set_block_sound(..., BlockSound.Wood)` (#495) | `done` |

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
| `ModMenu` config-screen entrypoint & metadata | `compat/ModMenu.java` | `MCAT` metadata + `icon.png` + `has_config_screen: true` + `on_screen_lifecycle` (`SCREEN_EVENT_OPEN_CONFIG`, #608) | `done` |
| `TheOneProbe` / `WailaUtil` block info provider | `WailaUtil` / `TheOneProbe` | Optional `theoneprobe.api.v1` `PROVIDER_KIND_BLOCK_INFO` (`CB_BLOCK_INFO`) via `top.blood` (`provides: ["treechop.theoneprobe.v1"]`, `optional_deps: ["theoneprobe"]`), reusing `TreeInfoSummary` + `tree_info_from_summary` + `treechop.waila.x_out_of_y_chops` (plus log count in extended/debug mode) and `set_block_imitate` clone item (Jade/WTHIT are external-loader mods) | `done` |
| `ProjectMMO`, `SilentGear`, `TinkersConstruct`, `MultiMine`, `Apotheosis`, `Terraformers` | Forge/Fabric third-party mods | Not on Marrow; no Forge/Fabric shims | `n/a` |

## 16. Core Gameplay Loop, Security, and Conservation Invariants

| Invariant | Status |
| --- | --- |
| Intercept & cancel breaking `treechop:chopped_log` (progressive `1..7` + fell) | `done` |
| Intercept & cancel breaking vanilla logs (`oak_log`, `birch_log`, etc., #543) | `done` |
| Client-side break prediction veto (`.ClientBlockBreak`, #642, zero air flicker) | `done` |
| Tool durability wear on every chop (`damage_player_item` + live `damagePerBlock`, Unbreaking, 0 in Creative, #465/#642) | `done` |
| Real loot-table drops on Survival fell / `dropLootOnFirstChop` / `chopped_log` break (Fortune, Silk Touch, `block_drops`, `fellCredit`, `DECAY`, final-hit snapshot, #543/#612) | `done` |
| Strict conservation (`<= N` logs, exact `N` when `dropLootForChoppedBlocks && !creative`, `loot_dropped` prevents `dropLootOnFirstChop` dupe) | `done` |
| Chop spilling onto adjacent logs & skipping horizontally-surrounded 3x3 interior logs | `done` |
| Neighboring-tree separation (`SMART` `DISTANCE`) & player log-house protection (`persistent=true`) | `done` |
| Strict BFS caps (`maxTreeBlocks`, `maxLeavesBlocks`, `max_probes`) verified on 10,000-log forest | `done` |
| Bounded per-tick felling queue (`256` ops/tick, `CmdRing` backpressure via `peek`, `expected_state_id` + `player_may_interact` guard) | `done` |
| Server-authoritative `NetC2s` (no client-sent block lists, permission lock, rate limit, fail-closed) | `done` |
| Fail-closed `TCSV` v1 save/load (CRC-32, truncation/corruption/NaN/self-ref/duplicate rejection) + passive removal cleanup | `done` |
| Bounded ReDoS-safe regex matcher (`4096` steps, depth `16`) + `/reload` `Data.data_revision()` invalidation | `done` |
| `@budget(max_heap_allocs: 0)` on detection, chop planning, math, shapes, regex, settings, codecs, and layout | `done` |
