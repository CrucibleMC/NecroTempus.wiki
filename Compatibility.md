# Compatibility and integrations

This page lists integration points present in the source; it is not a tested game-version compatibility matrix.

## Crucible and Bukkit-compatible server APIs

On server startup, NecroTempus installs its server boss-bar manager. If `io.github.crucible.api.CrucibleAPI` is available, it registers a `NecroTempusPlugin` with Crucible. Server mixins target Crucible's CraftBukkit `v1_7_R4` classes and connect Bukkit boss bars, player titles, player-list headers and footers, action bars, and longer player-list names to NecroTempus.

The team mixin raises the Bukkit scoreboard prefix and suffix cap to 32 characters, and the matching client packet mixin reads up to 32. These integrations target Crucible's server environment; the source does not establish support for a standalone Bukkit or arbitrary Spigot server.

## Server-list detection

The client checks the server's extended mod-list data for `Crucible` and `necrotempus` entries. When it finds them, the server list draws a NecroTempus icon and a tooltip with the advertised mod count. This is a client-side indicator based on server-list metadata; it does not test the server's gameplay compatibility.

### Captured example

![The reachable local Crucible server entry displays a NecroTempus icon in the multiplayer list.](wiki-assets/screenshots/server-detection.png)

*The local entry is the bottom row. The two disconnected rows above it are unrelated saved client entries. This capture verifies the icon; the hover text showed latency only, so the custom mod-count tooltip was not captured.*

## Angelica

When Angelica is loaded, client mixins can route glyphs, modern-font entries, and chat-head rendering through its batching font renderer. The main `glyphs` and `modernFonts` settings and their matching `angelicaGlyphsIntegration` and `angelicaModernFontsIntegration` settings control font integration. Entity glow selects an Angelica GL-state implementation when Angelica is present.

## Botania

The client recognizes Botania's Gaia Guardian class in the boss-display adapter list. A Botania client mixin adjusts Botania boss-bar layout according to the number of NecroTempus bars. The built-in adapter uses type `NONE` for that entity, so the converted NecroTempus bar is suppressed.

## CustomNPCs

Client mixins target CustomNPCs when the mod is loaded. NecroTempus creates a custom bar for an NPC when its own display settings allow a boss bar, and replaces the vanilla boss-status call. The built-in adapter for `noppes.npcs.entity.EntityCustomNpc` uses type `NONE`.

## CraftTweaker

NecroTempus reflectively registers exactly two Zen classes when CraftTweaker is available: `necrotempus.crafttweaker.BossBar` and `necrotempus.crafttweaker.Glyph`. See [CraftTweaker](CraftTweaker) for their methods and examples.

## Compatibility status

Source declarations confirm these integration points, but do not supply tested mod-version ranges or a runtime compatibility matrix. **TODO:** verify supported Crucible, Angelica, Botania, CustomNPCs, and CraftTweaker versions against clean client/server profiles.

## See also

- [Installation](Installation)
- [Server API](Server-API)
- [Boss bars](Boss-Bars)
- [Entity glow](Entity-Glow)
- [CraftTweaker](CraftTweaker)
