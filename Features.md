# Features

This page indexes NecroTempus's user-facing features and links to practical details for each one.

## Server-driven interfaces

- [Boss bars](Boss-Bars) — renders custom and adapted boss bars.
- [Titles](Titles) — displays timed title and subtitle components.
- [Action bars](Action-Bars) — displays short server-sent text above the hotbar.
- [Player list](Player-List) — customizes the Tab list, headers, footers, cells, heads, ping, and scores.
- [Entity glow](Entity-Glow) — outlines entities or coordinate volumes for a viewer.

## Client rendering

- [Scoreboard](Scoreboard) — changes the in-game scoreboard sidebar and its score/title presentation.
- [Custom glyphs](Custom-Glyphs) — draws registered textures when configured characters are rendered.
- [Modern fonts](Modern-Fonts) — loads additional font atlas entries for configured Unicode characters.
- [Chat heads](Chat-Heads) — draws a player head for a detected sender beside a chat message.

## Server and mod integrations

- [Compatibility and integrations](Compatibility) — documents Crucible/Bukkit API hooks, server detection, and explicit mod integrations found in source.
- [CraftTweaker](CraftTweaker) — documents the boss-bar and glyph script integrations.

## Requirements and configuration

The feature toggles and their defaults are listed on [Configuration](Configuration). Most server-driven interfaces require server code or a script to send data; installing the client mod by itself does not create a boss bar, title, action bar, player-list layout, or glow state.

## See also

- [Installation](Installation)
- [Server API overview](Server-API)
- [Troubleshooting](Troubleshooting)
