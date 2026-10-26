# Chat heads

This page explains how NecroTempus selects a sender profile and draws a small player head beside chat text.

## Sender lookup

`senderDetection` accepts four configured modes:

- `UUID_ONLY` uses the sender UUID supplied with the packet and does not fall back to a name when that UUID is absent.
- `UUID_AND_HEURISTIC` uses a supplied sender UUID when available and otherwise uses clickable-name and visible-name lookup.
- `HEURISTIC_ONLY` ignores the packet sender UUID and looks for a sender using the message's visible text and click events.
- `CLICK_EVENTS` uses only a `SUGGEST_COMMAND` or `RUN_COMMAND` click event that maps to a known player profile.

The heuristic paths build candidates from the server player list, custom player-list cells, and loaded players. The renderer resolves at most one sender head for a message. Minecraft 1.7.10 does not reliably distinguish system messages from player messages, so `handleSystemMessages` controls whether name scanning can include messages without server identity.

## Nickname aliases

When `detectNameAliases` is enabled, `nameAliases` accepts semicolon-separated `nickname=ProfileName` entries. The profile name must resolve to a player candidate. Malformed entries are skipped. See [Configuration](Configuration) for defaults and the related heuristic options.

## Skin source

Chat heads use the same skin resolver as the player list: entity skin, profile texture, configured fallback URL, then the default skin. The fallback settings are `enableHeadsFallback` and `headsFallbackURL` under `PlayerTab`.

## Verify

Join a server with another player present and check a message whose sender identity or visible name is available. If detection is unreliable on that server, test `UUID_ONLY` and `UUID_AND_HEURISTIC` separately and review the [sender-detection settings](Configuration).

### Captured example

![A head appears beside a chat message from the local Developer profile.](wiki-assets/screenshots/chat-heads.png)

*Captured after the local test player sent a normal chat message. This confirms the local sender path; a second-player UUID lookup was not exercised.*

## See also

- [Player list](Player-List)
- [Configuration](Configuration)
- [Compatibility](Compatibility)
- [Screenshot manifest](Screenshot-manifest)
