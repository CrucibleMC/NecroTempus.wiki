This wiki explains how to install, configure, and use NecroTempus on Minecraft 1.7.10, and how to integrate its server APIs.

## What NecroTempus does

NecroTempus connects Crucible server APIs to compatible clients and backports server-driven interfaces and rendering features to Minecraft 1.7.10. The server sends updates for supported features; the mod registers client interfaces and renderers to display them. [Source](https://github.com/CrucibleMC/NecroTempus/blob/a37b59471347d9d8ebdc6f6173a26b9fcd87b4b8/README.md#L11-L15)

## Feature overview

- [Boss bars](Boss-Bars)
- [Titles](Titles)
- [Action bars](Action-Bars)
- [Player list](Player-List)
- [Scoreboard](Scoreboard)
- [Entity glow](Entity-Glow)
- [Custom glyphs](Custom-Glyphs)
- [Modern fonts](Modern-Fonts)
- [Chat heads](Chat-Heads)
- [Server detection and integrations](Compatibility)

## Requirements

- Minecraft 1.7.10 with Forge 10.13.4.1614.
- Java 8, as listed by the project README.
- Omniconfig.
- A Mixin provider; the README names version 0.8.5 or newer and UniMixins as an example. The checked-in Mixin configurations declare `minVersion` as `0.8.5-GTNH`; see [Installation](Installation) for this version detail and a maintainer TODO.

## Wiki navigation

- Getting started
  - [Installation](Installation)
  - [Configuration](Configuration)
  - [Feature index](Features)
    - [Boss bars](Boss-Bars)
    - [Titles](Titles)
    - [Action bars](Action-Bars)
    - [Player list](Player-List)
    - [Scoreboard](Scoreboard)
    - [Entity glow](Entity-Glow)
    - [Custom glyphs](Custom-Glyphs)
    - [Modern fonts](Modern-Fonts)
    - [Chat heads](Chat-Heads)
- APIs and scripting
  - [Server API overview](Server-API)
  - [ActionBar API](ActionBar-API)
  - [BossBar API](BossBar-API)
  - [Title API](Title-API)
  - [PlayerTab API](PlayerTab-API)
  - [Glow API](Glow-API)
  - [CraftTweaker](CraftTweaker)
- Support and maintenance
  - [Compatibility and integrations](Compatibility)
  - [Troubleshooting](Troubleshooting)
  - [Development](Development)
  - [Contributing](Contributing)
  - [Release notes guidance](Release-notes)
- Reference and coverage
  - [Source evidence](Source-evidence)
  - [Screenshot manifest](Screenshot-manifest)
  - [Coverage report](Coverage-report)

## See also

- [README](https://github.com/CrucibleMC/NecroTempus/blob/a37b59471347d9d8ebdc6f6173a26b9fcd87b4b8/README.md)
- [Bukkit API additions in the existing wiki](Bukkit-Implemented-APIs)
