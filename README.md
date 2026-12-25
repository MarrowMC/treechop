# HT's TreeChop (Unofficial Marrow Port)

An **unofficial Marrow port** of [HT's TreeChop](https://github.com/hammertater/treechop) (`0.19.4`, commit `c4b3ea4076a1eec89b6b38aeeed2223843515c0e`, MIT) written from scratch in Blood for standalone vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with `hammertater` or Mojang Studios.

## Features

- **Progressive chopping & felling:** Chop any vanilla or modded log step-by-step in Survival or Creative. Each chop narrows `treechop:chopped_log` across all 56 upstream `ChoppedLogShape` variants and `chops = 1..7` (392 exact `MSH2` shapes and trimmed-box models), with zero-flicker client prediction veto (`.ClientBlockBreak`), `treechop:chop_wood` audio, and wood-chip particles.
- **Real multi-wood stripped textures:** Uses `Gpu.set_block_materials` (synced over `treechop:server_update_chops` and restored on reload) so oak, birch, spruce, jungle, acacia, dark oak, mangrove, cherry, pale oak, crimson, warped, stripped logs, wood/hyphae, huge mushroom stems (pore texture), bamboo blocks (when added to `treechop:choppables`), and modded `stripped_*` logs keep their own stripped texture and break particles. Includes `removeBarkOnInteriorLogs` stripped caps on exposed interior faces of 2x2+ trunks.
- **Real loot, durability & protection:** Rolls real Minecraft loot tables via `WorldWrite.drop_block_loot` (honoring Fortune, Silk Touch, `block_drops`, `fellCredit`, `DECAY`/`BREAK`/`IGNORE`, and `leafDecayExceptions`), wears tools via `WorldWrite.damage_player_item` (live `damagePerBlock` and Unbreaking, 0 in Creative), respects `player_may_interact` (world border and spawn protection), and never duplicates drops even with `dropLootOnFirstChop = true`.
- **Smart tree detection:** Priority-queue flood fill (`HORIZONTAL_AND_ABOVE`, `-y` heuristic) with 26-neighbor chopped-base discovery, `SMART` `LeavesBlock.DISTANCE` canopy separation (keeps neighboring trees intact), dedicated `hugeMushrooms` (distance 5, drooping caps) and `hugeFungi` (distance 6) detectors, `problematicLeavesTrees` (`SHORTEST_PATH`, distance 7), persistent-leaf filtering (protects player-built wooden houses), strict `maxTreeBlocks`/`maxLeavesBlocks` caps, and a bounded 256-op/tick felling queue.
- **Chop counting & spilling:** Exact `LOGARITHMIC` (`1 + a * ln(1 + (x - 1) / a)`) and `LINEAR` (`m * x + b`) formulas with `DOWN`, `NEAREST`, and `UP` rounding, `canRequireMoreChopsThanBlocks`, and automatic chop spilling onto nearby un-surrounded logs for tall and 2x2+ trees.
- **Block imitation & properties:** `BlockSound.Wood`, `ignitedByLava`, `NoteBlockInstrument.BASS`, `FireBlock` 5/5 flammability, piston-immovable, auto-waterlogging (2+ adjacent water sources, never lava), pick-block returning the original log, and `getDestroyProgress` inheriting the original log capped at `0.35`.
- **HUD, keybinds & settings screen:** Crosshair `ChopIndicator` in `HOOK_HUD_PHASE` (mirrored for left-handed players, hidden on F1/sneak/screens/spectator/non-trees), 3 rebindable keybinds (`Open Settings Overlay` default `N`, `Toggle Chopping`, `Cycle Sneak Behavior`) with local chat feedback, and a two-page `kit_vanilla` `ClientSettingsScreen` (pauses singleplayer, server-permission padlock icons, tooltips, Mod Menu `has_config_screen: true`).
- **Commands & sync:** Declarative Brigadier `/treechop chop <chopPos> <chopCount>` and `/treechop fell <chopPos>` (permission level 2+, `~` relative coordinates, `/execute` compatible), plus rate-limited, server-authoritative `NetC2s`/`NetS2c` settings and permission sync and `TCSV` v1 CRC-32 world persistence.
- **Translations & tags:** All 6 upstream locales (`en_us`, `it_it`, `ja_jp`, `pt_br`, `ru_ru`, `zh_cn`) and 9 `26.4.1` block tags (`treechop:*`, `minecraft:*`, `c:*`, `carryon:*`).

## Documented Core ABI Boundaries

Three minor non-gameplay-blocking upstream details sit outside Marrow's current core ABI (see [`PARITY.md`](PARITY.md)):

- **Crosshair inverse-color blend:** `ChopIndicator` draws a crisp 1 px dark drop shadow instead of `ONE_MINUS_DST_COLOR` blending (Marrow's UI pipeline does not expose an invert-blend variant).
- **Custom `treechop:chopping` loot-context param set & conditions:** Upstream's shipped `data/treechop/loot_table/chopping/chopped_log.json` is empty (zero pools). Third-party datapacks on Marrow can match `treechop:chopped_log`'s `chops=1..7` blockstate property directly with `minecraft:block_state_property`.
- **Secondary `BlockImitator` flags:** `set_block_imitate` delegates pick-block (`getCloneItemStack`) and `getDestroyProgress` (capped at `0.35`); drops, chop audio, and collision shapes are handled directly by `drop_block_loot`, `treechop:chop_wood` + `BlockSound.Wood`, and `MSH2`.

## Testing

```sh
marrow check . --strict-wiring
marrow test . --sdk <path-to-marrow-sdk> --db <unique-temp-db>
```

## License

MIT. See [`LICENSE`](LICENSE), [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
