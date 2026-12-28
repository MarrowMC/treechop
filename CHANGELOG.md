# Changelog

All notable changes to this unofficial Marrow port of HT's TreeChop are recorded here.

## 2026-12-28 v0.0.3

### Highlights

- The chop indicator inverts the colours behind it, like Minecraft's own crosshair, so you can see it on any background. ([#7](https://github.com/MarrowMC/treechop/pull/7))
- Requires Marrow `v0.3.16` or newer.

**Full Changelog**: https://github.com/MarrowMC/treechop/compare/v0.0.2...v0.0.3

## 2026-12-26 v0.0.2

### Highlights

- Enables automatic bundling of Marrow's 320 conventional `c:*` tags and bumps the minimum SDK requirement to `^0.3.8` for Marrow `v0.3.9` compatibility.
- Retains `c:huge_mushrooms`, `c:mushroom_caps`, and `c:mushroom_stems` alongside the seeded tag pack because none of the three are in Marrow's default 320-tag set.

### Compatibility & Packaging

#### Improvements

- Added `include_c_tags: true` to `marrow.blood` so `marrow fuse` bundles Marrow's 320 conventional `c:*` tags automatically without extra CLI flags.
- Bumped `version` to `0.0.2` and `sdk` to `^0.3.8` in `marrow.blood`.
- Audited all `data/c/` block tags and `#c:*` references against Marrow's seeded `c:*` tag set; kept `data/c/tags/block/{huge_mushrooms,mushroom_caps,mushroom_stems}.json` with zero redundant duplicates.
- Verified zero `MeshInstance.light_mat` usage and passed `marrow fuzz` conservation checks across both `0.05` and `0.25` fault rates.

## 2026-12-25 v0.0.1

### Highlights

- Initial unofficial Marrow port of [HT's TreeChop](https://github.com/hammertater/treechop) `0.19.4` (commit `c4b3ea40`, MIT) written from scratch in Blood for standalone vanilla Minecraft `26.4.1`.
- Progressive Survival chopping and felling on vanilla and modded logs with real loot tables, tool durability wear, zero-flicker client prediction veto, and per-position stripped-wood rendering across all vanilla wood types, stems, hyphae, huge mushrooms, and bamboo blocks (when added to `treechop:choppables`).
- Requires Marrow `v0.3.8` or newer (post-`v0.3.7` runtime `58fc9a0b+`, `SDK_SCHEMA_HASH = 0x75E47FD5CE045EB3`). Not made by, endorsed by, or affiliated with `hammertater` or Mojang Studios.

### Gameplay & World

#### Improvements

- Added `treechop:chopped_log` (no `BlockItem`) with `waterlogged`, `chops` (`1..7`), and all 56 upstream `ChoppedLogShape` variants (392 exact `MSH2` outline, collision, and raycast boxes and 392 trimmed-box models).
- Added `BlockSound.Wood` and `MBLX` block extras (`ignitedByLava`, `NoteBlockInstrument.BASS`, `propagatesSkylightDown`, `PUSH_IMMOVEABLE`, `FireBlock` 5/5 flammability, and fallback `minecraft:oak_log` pick-block).
- Wired `WorldWrite.set_block_imitate` so pick-block returns the original log and `getDestroyProgress` inherits the original log's mining speed capped at `0.35`.
- Wired real Survival chopping and felling on vanilla logs via `HOOK_BLOCK_BREAK`, `.ClientBlockBreak` prediction veto, `WorldWrite.drop_block_loot` (honoring Fortune, Silk Touch, `block_drops`, `fellCredit`, `DECAY`/`BREAK`/`IGNORE`, and `leafDecayExceptions`), `WorldWrite.damage_player_item` (using live `DataComponents.TOOL.damagePerBlock()` and Unbreaking), and `WorldRead.player_may_interact` (world border and spawn protection).
- Implemented exact upstream `LazyTreeData` tree detection (default `SMART` `DISTANCE` canopy separation, `HugeMushroom` 14-neighbor distance 5, `HugeFungus` distance 6, `ProblematicLeaves` 26-neighbor `SHORTEST_PATH` distance 7), chop spilling, 3x3 surrounded-block skipping, strict `maxTreeBlocks`/`maxLeavesBlocks` caps, and a bounded 256-op/tick felling queue.
- Implemented exact `LOGARITHMIC` and `LINEAR` chop counting with `DOWN`, `NEAREST`, and `UP` rounding, `canRequireMoreChopsThanBlocks`, and a reload-invalidated 1024-entry cache.
- Added all 39 common and 10 client config options (including `choppingRequiresFastBreakingTool` via `TOOL_CHECK_FAST_TOOL` and a bounded ReDoS-safe regex `ResourceIdentifier` matcher), plus automatic tag-cache refresh on `/reload`.
- Added declarative Brigadier `/treechop chop <chopPos> <chopCount>` and `/treechop fell <chopPos>` commands (permission level 2+, `~` relative coordinates, `/execute` compatible).
- Added `TCSV` v1 CRC-32 world persistence storing canonical `original_state_name` strings and per-player `SyncedChopData`, plus rate-limited, server-authoritative `NetC2s`/`NetS2c` settings and permission sync.

#### Bug fixes

- Fixed upstream `dropLootOnFirstChop` double-drop by honoring `dropLootForChoppedBlocks` and persisting `loot_dropped` per chopped log.
- Fixed upstream `SupportFactor` save/load type mismatch (`f64` instead of `int`) and stale `ChopCounting` cache on config reload.
- Fixed upstream `/treechop` destroying non-choppable blocks such as bedrock, and restricted auto-waterlogging to water sources instead of lava.
- Fixed upstream `TreeCache` misses on unchopped logs, swapped sneak-tooltip polarity, and unchecked `% len` packet enum decoding.

### Visuals, Audio & UI

#### Improvements

- Wired client-side `Gpu.set_block_materials` (synced over `treechop:server_update_chops` and restored across reload, dimension change, and resource-pack reload) to render each chopped log's real stripped wood texture, break particles, and `removeBarkOnInteriorLogs` interior caps on 2x2+ trunks.
- Added `treechop:chop_wood` (7 mono 44.1 kHz Vorbis sounds), `PARTICLE_FLAG_BLOCK` wood-chip bursts on every chop, and `level_event(2001)` break effects on sampled felled logs and leaves.
- Added the crosshair `ChopIndicator` in `HOOK_HUD_PHASE` (`HUD_PHASE_POST_HUD`, behind screen blur, chat, and toasts), mirrored horizontally for left-handed players via `PLAYER_FLAG_LEFT_HANDED` and `Ui.sprite_ex`.
- Added the two-page native `kit_vanilla` `ClientSettingsScreen` (`SCREEN_FLAG_PAUSE`, locked-setting padlock icon, optional tooltips, `has_config_screen: true` + `SCREEN_EVENT_OPEN_CONFIG` for Mod Menu) and all 3 rebindable `TBL_KEYBIND` entries (`open_settings_overlay` default `N`, `toggle_chopping`, `cycle_sneak_behavior`) with `Ui.add_client_message` hotkey feedback.
- Included all 6 upstream translations (`en_us`, `it_it`, `ja_jp`, `pt_br`, `ru_ru`, `zh_cn`) with `26.4.1` Controls-screen keybind aliases and 9 migrated `26.4.1` block tags.

### Credits

- Thanks to `hammertater` for creating HT's TreeChop (MIT), `elinka47` for the upstream `ja_jp` localization, and `BigPhobos` for the upstream mono chop sounds.
