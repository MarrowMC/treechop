# Third-Party Notices and Provenance

`treechop` is an **unofficial Marrow port** of **HT's TreeChop** written from scratch in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with `hammertater` or Mojang Studios.

## Upstream Project

- **Name:** HT's TreeChop
- **Author:** `hammertater`
- **Repository:** https://github.com/hammertater/treechop
- **Pinned branch:** `1.21.4` (upstream version `0.19.4`, plus `ja_jp` localization and mono chop sounds)
- **Pinned commit SHA:** `c4b3ea4076a1eec89b6b38aeeed2223843515c0e` (2026-08-13)
- **License:** MIT License (`Copyright (c) 2020 hammertater`), preserved verbatim in [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)
- **Upstream `LICENSE` blob SHA:** `ff3363db39c35c0892d30148f24bda4fc353817b`

## Included Upstream Assets (MIT)

- `assets/treechop/sounds/chop_wood1.ogg` through `chop_wood7.ogg` (7 mono 44.1 kHz Vorbis files, authored by `hammertater` in commit `dfaa07e2`, converted to mono by `BigPhobos` in upstream PR #327) and `assets/treechop/sounds.json`.
- `assets/treechop/textures/gui/sprites/widget/chop_indicator.png` (20x20 custom pixel axe indicator, re-encoded as RGBA PNG with non-pixel metadata chunks stripped).
- `assets/treechop/lang/{en_us,it_it,ja_jp,pt_br,ru_ru,zh_cn}.json` (all 59 upstream keys per locale, including `ja_jp` contributed by `elinka47` in upstream PR #332, plus 4 `key.treechop.*` / `key.category.treechop.keys` aliases for Minecraft `26.4.1` Controls registration).
- `data/` block tag definitions (`treechop:choppables`, `treechop:chopped_logs`, `treechop:leaves_like`, `minecraft:logs_that_burn`, `minecraft:mineable/axe`, `c:huge_mushrooms`, `c:mushroom_caps`, `c:mushroom_stems`, `carryon:block_blacklist`) and empty `data/treechop/loot_table/blocks/chopped_log.json`, migrated to Minecraft `26.4.1` directory paths.

## Excluded Upstream Files and Clean-Room Replacements

- **`tests/forge-tests/`:** Excluded completely. Its `META-INF/mods.toml` contains a leftover template `license="All rights reserved"` line. No code or data was copied from `tests/`.
- **`assets/treechop/textures/gui/sprites/widget/{widgets,toggle_*,page_*}.png`:** Excluded completely because the button shading and padlock overlay resemble vanilla Minecraft `widgets.png` art. The in-game settings screen is built cleanly with Marrow's native `kit_vanilla` 9-slice bevels, chunky beveled `ON`/`OFF` buttons, pixel page buttons, and a clean-room integer-pixel padlock icon.
- **`assets/treechop/models/block/chopped_log*.json`:** Clean-room static trimmed-box models referencing vanilla runtime atlas IDs (`minecraft:block/stripped_oak_log`, `minecraft:block/stripped_oak_log_top`). Zero Mojang texture files are bundled in this repository.
- **`shared/src/main/resources/logo.png` and `docs/*`:** Not copied (legacy screenshot). `assets/treechop/icon.png` is a clean-room 64x64 beveled dark-slate badge framing the MIT `chop_indicator.png` sprite, and `assets/treechop/textures/block/interior_{d,u,n,s,w,e}.png` are clean-room 16x16 fully transparent placeholder sprites for `removeBarkOnInteriorLogs`.
- **`data/treechop/loot_table/chopping/chopped_log.json`:** Held back while Marrow lacks custom `LootContextParamSet` registration (`TC-GAP-13`), because its `"type": "treechop:chopping"` header fails vanilla `26.4.1` loot-table parsing (the upstream file has zero pools).
- **All Java/Gradle/Mixin/loader files:** Not copied or executed. All `.blood` files are clean-room implementations targeting standalone Marrow.
