# Modern fonts

This page describes the resource-driven font atlas entries that extend NecroTempus's client text rendering.

## Resource definitions

When `modernFonts` is enabled, the client scans loaded resource domains for `glyphs/modern_fonts.json`. Each provider maps strings of Unicode code points in `chars` to cells in the texture named by `file`. Optional `height` and `ascent` values default to 8 and 7. The atlas is divided into rows and columns from the `chars` data; visible pixels determine each glyph's width.

NecroTempus ships `nonlatin_european.png` and `accented.png` atlases with a corresponding `assets/necrotempus/glyphs/modern_fonts.json` provider file. The font map is initialized during client resource loading; the loader ignores later resource reloads after it has registered entries. Restart the client after changing the font configuration or atlas data.

## Angelica

`angelicaModernFontsIntegration` enables the matching provider for Angelica's batching renderer only when `modernFonts` is enabled. The two settings are independent of the custom glyph module; see [Configuration](Configuration).

## Verify

Display text containing a character present in the shipped atlas, such as accented, Greek, or Cyrillic text, and confirm the glyph is drawn instead of a missing-character box. The available characters are defined by the `chars` arrays in the provider file.

### Captured example

![Greek and Cyrillic text rendered in the modern font atlas in client chat.](wiki-assets/screenshots/glyphs-modern-fonts-chat.png)

*The local Minecraft 1.7.10 client rendered `Γειά Жуки` from the shipped font atlas. See the [screenshot manifest](Screenshot-manifest) for the capture state.*

## See also

- [Custom glyphs](Custom-Glyphs)
- [Configuration](Configuration)
- [Compatibility](Compatibility)
- [Screenshot manifest](Screenshot-manifest)
