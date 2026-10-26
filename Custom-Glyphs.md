# Custom glyphs

This page explains how NecroTempus maps selected characters to texture regions rendered by the client font renderer.

## Resource definitions

When the `glyphs` option is enabled, the client scans loaded resource domains for `glyphs/glyphs.json`. Each entry supplies a target character, a texture resource location, horizontal and vertical padding, source width and height, and a fit mode. `charWidth` is optional. Glyphs render anywhere the supported font renderer is used, including custom inventory layouts.

The supported fit modes are `NONE`, `VERTICALLY`, and `CONTAINS`. If `charWidth` is set to a non-negative value, it overrides the width calculated from the fit mode.

This definition is copied from the shipped `assets/necrotempus/glyphs/glyphs.json`:

```json
{
  "target": "\u1f7f",
  "resource": "minecraft:textures/items/cake.png",
  "horizontalPadding": 0,
  "verticalPadding": 0,
  "width": 16,
  "height": 16,
  "fitMode": "CONTAINS"
}
```

The `resource` value is a Minecraft resource location and must resolve to a texture available to the client. Script authors can also register or unregister glyphs with CraftTweaker; see [CraftTweaker](CraftTweaker).

## Angelica

`angelicaGlyphsIntegration` enables glyph handling in Angelica's batching font renderer only when `glyphs` is enabled. Both settings are described in [Configuration](Configuration).

## Verify

Render the target character in chat or another font-rendered UI. Check that it draws the configured texture and that the selected fit mode and padding match the intended layout.

## See also

- [Modern fonts](Modern-Fonts)
- [Configuration](Configuration)
- [CraftTweaker](CraftTweaker)
- [Screenshot manifest](Screenshot-manifest)
