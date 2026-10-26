# Scoreboard

This page documents NecroTempus's in-game scoreboard sidebar rendering and related team-name limits.

## Sidebar display

When enabled, NecroTempus replaces the vanilla sidebar renderer. It displays at most the last 15 scores, can hide their numeric values, and supports formatted team names containing `||` as two aligned text parts. The title uses a background shade controlled by `titleBackground`.

`ScoreBoard` enables the renderer, `hideScores` defaults to `true`, and `titleBackground` defaults to `false`; see [Configuration](Configuration).

## Team prefixes and suffixes

The Crucible Bukkit `CraftTeam` integration raises the team prefix and suffix limit from 16 to 32 characters. The client team packet reader accepts up to the same minimum length so the strings can reach the client.

## Verify

Use a server scoreboard objective displayed in the sidebar. Confirm the configured score visibility and title background, then test a team prefix or suffix of up to 32 characters on the Crucible integration.

### Captured example

![A scoreboard sidebar titled NecroTempus shows the Alpha entry while hiding its numeric score.](wiki-assets/screenshots/scoreboard-sidebar.png)

*Captured in a local Minecraft 1.7.10 test world with `ScoreBoard=true` and `hideScores=true`. The manifest records the objective and entry commands.*

## See also

- [Configuration](Configuration)
- [Compatibility](Compatibility)
- [Player list](Player-List)
- [Troubleshooting](Troubleshooting)
