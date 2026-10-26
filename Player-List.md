# Player list

This page describes NecroTempus's Tab-list rendering, including custom header/footer text and cells.

## Display behavior

The custom list opens with Minecraft's player-list key. It can show a server-supplied header and footer, custom player cells, heads, ping bars or numeric ping, and an associated scoreboard value when the cell requests one. With no custom list, the client builds a list from server player information. The renderer caps a custom list at 80 cells.

The `PlayerTab` model carries the cells, whether heads are requested, and optional header/footer components. The client setting `drawPlayersHeads` can disable heads even when the supplied list requests them. See the [PlayerTab API](PlayerTab-API) for field and manager signatures.

The player-list settings are in [Configuration](Configuration): `PlayerTab`, `drawNumberedPing`, `drawPlayersHeads`, `extraPaddingBars`, `enableHeadsFallback`, and `headsFallbackURL`. The fallback URL is used only when the profile has no usable skin; the same skin resolver is used by [chat heads](Chat-Heads).

## Verify

Open the player list while connected to a server. Check that any supplied header/footer appears, then compare the head and ping display after changing the corresponding client setting and restarting.

## Captured example

![A custom player list shows its header, the Developer profile head and name, ping bars, and footer.](wiki-assets/screenshots/player-list.png)

*Captured on the local Crucible server with Tab held while pressing F2. This example contains one player cell.*

## See also

- [PlayerTab API](PlayerTab-API)
- [Chat heads](Chat-Heads)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
