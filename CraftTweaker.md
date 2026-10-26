# CraftTweaker

This page shows the two ZenScript integrations registered by NecroTempus in the verified source revision.

## Setup

CraftTweaker is optional. When it is present during mod initialization, NecroTempus registers the Zen classes `necrotempus.crafttweaker.BossBar` and `necrotempus.crafttweaker.Glyph`. If registration is unavailable, the mod logs the warning `CraftTweaker is not available.`

The source registers exactly these two classes. Their scripted actions affect the client: boss-bar adapters are added to or removed from the client adapter list, and glyphs are registered in or removed from the client glyph registry.

## Customize a boss-bar adapter

Use the fully qualified entity class name, the bar style identifier, and an RGB integer. This example changes the Ender Dragon adapter:

```zenscript
necrotempus.crafttweaker.BossBar.customize("net.minecraft.entity.boss.EntityDragon", "notched_10", 0x44AAFF);
```

The registered method is `customize(String entity, String type, int color)`. `type` is parsed by the boss-bar type parser; built-in identifiers include `flat`, `notched_6`, `notched_10`, `notched_12`, `notched_20`, and `none`. The entity string must match the runtime class name exactly. `customize` adds another adapter, so a later matching entry takes precedence during the renderer's adapter scan.

## Register a custom glyph

Register a non-empty target string, a texture resource location, padding, source dimensions, and a fit mode:

```zenscript
necrotempus.crafttweaker.Glyph.register("✦", "minecraft:textures/items/cake.png", 0, 0, 16, 16, "CONTAINS");
```

The class also registers these methods:

- `register(String target, String resource, int horizontalPadding, int verticalPadding, int width, int height)` — defaults to fit mode `NONE` and character width `-1`.
- `register(String target, String resource, int horizontalPadding, int verticalPadding, int width, int height, String fitMode)` — defaults character width to `-1`.
- `register(String target, String resource, int horizontalPadding, int verticalPadding, int width, int height, String fitMode, int charWidth)`.
- `unregister(String target)`.

Only the first character of `target` is used; do not pass an empty string. Fit mode matching is case-insensitive, and an unknown mode falls back to `NONE`. A non-negative `charWidth` overrides the width calculated from the fit mode. The texture must exist in a resource domain loaded by the client.

## See also

- [Boss bars](Boss-Bars)
- [Custom glyphs](Custom-Glyphs)
- [Compatibility](Compatibility)
- [Configuration](Configuration)
