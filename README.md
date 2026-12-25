# HT's TreeChop (Unofficial Marrow Port)

An **unofficial Marrow port** of [HT's TreeChop](https://github.com/hammertater/treechop) (`0.19.4`, commit `c4b3ea4076a1eec89b6b38aeeed2223843515c0e`, MIT) written from scratch in Blood for standalone vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with `hammertater` or Mojang Studios.

## Status

**In progress (`BLOCKED_ON_CORE`, untagged).** All pure logic, content definitions, 392 progressive `chopped_log` shapes and models, tree detection, chop counting, configs, binary save/network codecs, commands, settings screen, crosshair indicator, sounds, tags, and translations are implemented and tested against Marrow snapshot `8a9777f1`. Survival vanilla-log interception, real loot-table rolling, per-position stripped-log material rendering, tool durability wear, keybind rebinding queries, and a few smaller host hooks are waiting on Marrow core PRs before `v0.0.1` is tagged. See [`PARITY.md`](PARITY.md) for the exact row-by-row status.

## Features

- **Progressive `treechop:chopped_log` block:** All 56 upstream `ChoppedLogShape` variants across `chops = 1..7` (392 exact `MSH2` outline/collision/raycast boxes and trimmed-box block models), `waterlogged` support (auto-waterlogs when 2 or more of N/E/S/W/UP are water sources), piston-immovable, no `BlockItem`, and persisted `original_state` by canonical block-state name so saves survive registry shifts.
- **Exact upstream tree detection:** Priority-queue flood fill (`HORIZONTAL_AND_ABOVE`, `-y` heuristic) with 26-neighbor chopped-base discovery, `SMART` `LeavesBlock.DISTANCE` canopy separation (keeps neighboring trees intact), `SHORTEST_PATH` mode for `problematicLeavesTrees`, dedicated `hugeMushrooms` (`ADJACENTS_AND_BELOW`, distance 5) and `hugeFungi` (distance 6) detectors, persistent-leaf filtering (protects player-built wooden houses), and strict `maxTreeBlocks` / `maxLeavesBlocks` caps.
- **Chop counting and spilling:** Exact `LOGARITHMIC` (`1 + a * ln(1 + (x - 1) / a)`) and `LINEAR` (`m * x + b`) formulas with `DOWN`, `NEAREST`, and `UP` rounding, `canRequireMoreChopsThanBlocks`, reload-invalidated 1024-entry cache, and automatic chop spilling onto nearby un-surrounded logs for tall and 2x2+ trees.
- **Bounded felling queue:** Drains large felled trees in bounded per-tick batches (256 blocks/tick) to avoid `CmdRing` overflow and server-tick spikes.
- **Server-authoritative settings and sync:** Per-player `choppingEnabled`, `sneakBehavior` (`NONE` / `INVERT_CHOPPING`), `treesMustHaveLeaves`, and `chopInCreativeMode`, synced over `NetC2s`/`NetS2c` with server `Permissions` enforcement (all 8 `canBe*` flags), strict fail-closed decoding, and per-player rate limiting.
- **Native pixel-art UI and HUD:** Two-page `ClientSettingsScreen` built on `kit_vanilla` (default key `N`, `Escape` or `Done` to close, locked-setting padlock icon, optional tooltips) and crosshair `ChopIndicator` HUD with configurable `xOffset`/`yOffset`.
- **Commands (permission level 2+):** `/treechop chop <x> <y> <z> <chopCount>` and `/treechop fell <x> <y> <z>` (supports `~` relative coordinates for player senders).
- **Audio, tags, and translations:** `treechop:chop_wood` (7 mono `.ogg` sounds), `26.4.1` block tags (`treechop:*`, `minecraft:*`, `c:*`, `carryon:*`), and all 6 upstream locales (`en_us`, `it_it`, `ja_jp`, `pt_br`, `ru_ru`, `zh_cn`).

## Testing

```sh
marrow test . --sdk <path-to-marrow-sdk> --db <unique-temp-db>
```

## License

MIT. See [`LICENSE`](LICENSE), [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
