# Documentation coverage report

This report describes the scope and evidence of the English NecroTempus Wiki as of source revision [`a37b59471347d9d8ebdc6f6173a26b9fcd87b4b8`](https://github.com/CrucibleMC/NecroTempus/tree/a37b59471347d9d8ebdc6f6173a26b9fcd87b4b8).

## Covered features

| Feature | Documentation |
| --- | --- |
| Installation and runtime requirements | [Installation](Installation) |
| Configuration defaults and effects | [Configuration](Configuration) |
| Boss bars and entity adapters | [Boss bars](Boss-Bars), [BossBar API](BossBar-API) |
| Titles and subtitles | [Titles](Titles), [Title API](Title-API) |
| Action bars | [Action bars](Action-Bars), [ActionBar API](ActionBar-API) |
| Player list, cells, heads, ping, and scores | [Player list](Player-List), [PlayerTab API](PlayerTab-API) |
| Scoreboard sidebar and Crucible team-name limits | [Scoreboard](Scoreboard) |
| Entity and coordinate-volume glow | [Entity glow](Entity-Glow), [Glow API](Glow-API) |
| Custom glyph resource definitions | [Custom glyphs](Custom-Glyphs) |
| Modern-font atlas providers | [Modern fonts](Modern-Fonts) |
| Chat-head sender lookup and aliases | [Chat heads](Chat-Heads) |
| Crucible server-list detection and integrations | [Compatibility](Compatibility) |
| CraftTweaker boss-bar and glyph support | [CraftTweaker](CraftTweaker) |
| Development, contribution, troubleshooting, and release guidance | [Development](Development), [Contributing](Contributing), [Troubleshooting](Troubleshooting), [Release notes](Release-notes) |
| Public Java API | [Server API](Server-API), [ActionBar API](ActionBar-API), [BossBar API](BossBar-API), [Title API](Title-API), [PlayerTab API](PlayerTab-API), [Glow API](Glow-API) |

The config reference lists all 22 settings declared by `NecroTempusConfig`, including defaults and the settings that depend on Angelica. The API references were checked against the public Java classes at the revision above. The existing Wiki pages [Bukkit API additions](Bukkit-Implemented-APIs) and [CraftTweaker support](Craft-Tweaker-%28Mine-Tweaker%29-Support) were preserved.

## Captures

The [screenshot manifest](Screenshot-manifest) has 10 entries, one for each indexed visual feature/state. Eight states have real client captures: boss bars, titles, action bars, scoreboard, custom glyphs, modern fonts, chat heads, and the Crucible server-list icon. The glyph and modern-font entries share one screenshot. Player-list and entity-glow captures remain pending: the UI controller could not hold Tab open, and no glow outline was visible in the tested Angelica client. No synthetic imagery or placeholder image files are used.

## Known gaps and maintainer TODOs

- The README states Java 8 as a user requirement while the checked-in CI and release workflows build with JDK 25. Maintainers should confirm the supported runtime matrix across the intended launchers and server distributions.
- The README names Mixin 0.8.5 or newer and gives UniMixins as an example, while checked-in mixin configs declare `minVersion` as `0.8.5-GTNH`. Confirm the production Mixin provider and version requirement.
- Source includes integration hooks for Botania and CustomNPCs, but no tested mod-version compatibility matrix is published.
- Source includes Angelica-specific font, chat-head, and glow hooks. Tested Angelica versions and renderer combinations are not established by this documentation pass.
- The `ActionBar.time` unit and accepted range are not documented in source.
- The config path is verified for development runs, but production launcher and Omniconfig file locations are not documented.
- API and integration descriptions are source-backed, not proof that every server/mod version combination has been exercised in a live multiplayer environment.
- `Release-notes.md` records release-note guidance; no release history was inferred where the repository did not provide verified entries.

## Validation status

- Source claims are pinned to the revision above and indexed in [Source evidence](Source-evidence).
- The client was launched against an isolated local Crucible server to produce the captures. The local screenshot harness passed the Gradle test suite, and `gradlew.bat build` completed successfully.
- The final local scan checked 30 Wiki Markdown pages (28 planned pages and two preserved legacy pages), all internal page links, paired code fences, duplicate headings, and local image targets. It found no broken links, missing images, unpaired fences, or duplicate headings.
- All Markdown image references resolve to real PNGs. The manifest contains 10 visual states: eight complete and two pending.
- The planned page inventory and both preserved legacy pages are present. `git diff --check` is clean; no pre-existing Wiki page is deleted.

## See also

- [Home](Home)
- [Feature index](Features)
- [Screenshot manifest](Screenshot-manifest)
- [Source evidence](Source-evidence)
