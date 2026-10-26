# Configuration

This page lists the Omniconfig settings declared by `NecroTempusConfig` and explains which changes require a restart.

## File location and editing

NecroTempus registers `NecroTempusConfig` with Omniconfig during pre-initialization. In this checkout's development runs, the generated files are `run/client/config/NecroTempusConfig.cfg` and `run/server/config/NecroTempusConfig.cfg`; a game instance writes under its own configuration directory. Edit the matching instance file while the game or server is stopped, then restart it.

The file uses Forge-style category blocks and typed entries such as `B:` for booleans, `I:` for integers, and `S:` for strings. Keep each key in its declared category.

**TODO:** The repository does not document the config path for every launcher or Omniconfig version. Confirm the production-instance path and any in-game editing workflow with a maintainer.

## Player list

| Category | Key | Type and default | Effect |
| --- | --- | --- | --- |
| `PlayerTab` | `PlayerTab` | Boolean, `true` | Enables the player-list module. |
| `PlayerTab` | `drawNumberedPing` | Boolean, `false` | Shows numeric ping instead of ping bars. |
| `PlayerTab` | `drawPlayersHeads` | Boolean, `true` | Allows player heads in the list. |
| `PlayerTab` | `extraPaddingBars` | Boolean, `true` | Adds extra padding when drawing ping bars. |
| `PlayerTab` | `enableHeadsFallback` | Boolean, `true` | Uses the configured URL when a profile has no usable skin. |
| `PlayerTab` | `headsFallbackURL` | String, `https://crafatar.com/skins/%uuid%.png` | Fallback skin URL; supports `%name%`, `%uuid%`, and `%uuidTrim%`. |

## Scoreboard

| Category | Key | Type and default | Effect |
| --- | --- | --- | --- |
| `Scoreboard` | `ScoreBoard` | Boolean, `true` | Enables NecroTempus's scoreboard HUD rendering. |
| `Scoreboard` | `hideScores` | Boolean, `true` | Hides numeric values in the sidebar. |
| `Scoreboard` | `titleBackground` | Boolean, `false` | Uses a darker background behind the scoreboard title. |

## Glyphs and fonts

| Category | Key | Type and default | Effect |
| --- | --- | --- | --- |
| `Glyphs` | `glyphs` | Boolean, `true` | Enables custom glyph loading and rendering. |
| `ModernFonts` | `modernFonts` | Boolean, `true` | Enables modern font loading and rendering. |

## Chat heads

| Category | Key | Type and default | Effect |
| --- | --- | --- | --- |
| `ChatHeads` | `ChatHeads` | Boolean, `true` | Enables player heads beside chat messages. |
| `ChatHeads` | `senderDetection` | String, `UUID_AND_HEURISTIC` | Sender lookup mode: `UUID_ONLY`, `UUID_AND_HEURISTIC`, `HEURISTIC_ONLY`, or `CLICK_EVENTS`. |
| `ChatHeads` | `smartHeuristics` | Boolean, `true` | Stops fallback name lookup after a server UUID, unless `handleSystemMessages` is enabled. |
| `ChatHeads` | `handleSystemMessages` | Boolean, `true` | Scans names in messages without server identity; 1.7.10 does not reliably distinguish system chat. |
| `ChatHeads` | `detectNameAliases` | Boolean, `true` | Uses configured nicknames when detecting senders. |
| `ChatHeads` | `nameAliases` | String, empty | Nickname-to-profile mappings separated by `;`, for example `nick=ProfileName`. |

## Angelica integration

| Category | Key | Type and default | Effect |
| --- | --- | --- | --- |
| `Angelica` | `angelicaGlyphsIntegration` | Boolean, `true` | Enables custom glyphs in Angelica's font renderer. |
| `Angelica` | `angelicaModernFontsIntegration` | Boolean, `true` | Enables modern fonts in Angelica's font renderer. |

Each Angelica setting works only when its matching main feature (`glyphs` or `modernFonts`) is also enabled. Enabling an Angelica setting does not override a disabled feature.

## Entity glow

| Category | Key | Type and default | Effect |
| --- | --- | --- | --- |
| `EntityGlow` | `enableEntityGlow` | Boolean, `true` | Enables the entity glow outline renderer. |
| `EntityGlow` | `glowOutlineWidth` | Integer, `1`; range `1`–`4` | Sets outline thickness in screen pixels. |
| `EntityGlow` | `glowDebugKey` | Boolean, `false` | Development option that registers local glow test key bindings. |

## Restart and invalid settings

`NecroTempusConfig` is annotated `reloadable = false`. Restart the game after changing client settings; the README also explicitly requires a client restart after changing glyph/font options. The modern-font loader ignores later resource reloads once its map has been populated.

Use one of the four listed `senderDetection` values. The code trims and uppercases the string before matching modes, but unknown values are not reported as a dedicated configuration error. For aliases, use `nickname=ProfileName` entries separated by semicolons; the profile must be discoverable from the server player list or a loaded entity.

If a feature behaves unexpectedly, restore that option's documented default and restart before testing another setting. See [Troubleshooting](Troubleshooting).

## See also

- [Installation](Installation)
- [Player list](Player-List)
- [Chat heads](Chat-Heads)
- [Custom glyphs](Custom-Glyphs)
- [Modern fonts](Modern-Fonts)
- [Entity glow](Entity-Glow)
