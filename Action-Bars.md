# Action bars

This page explains the short message displayed in Minecraft's action-bar position above the hotbar.

## Display behavior

The server sends an action-bar component to selected players. The client passes its text to Forge's in-game overlay and assigns the component's `time` integer to the overlay's display counter. A remove packet clears that counter.

Use the [ActionBar API](ActionBar-API) to create, send, or remove an action bar. The current API serializes the unformatted text string.

### Captured example

![A NecroTempus action-bar message appears just above the hotbar.](wiki-assets/screenshots/action-bars.png)

*Captured from a local server-sent `ActionBar` before its display counter expired.*

## Verify

Send an action bar from server code to a connected NecroTempus client and confirm that it appears above the hotbar. If it does not appear, check that the server sent the packet and the client received the NecroTempus mod channel.

**TODO:** The source does not document the accepted range or user-facing unit for `ActionBar.time`; the implementation forwards it to Forge's overlay counter.

## See also

- [ActionBar API](ActionBar-API)
- [Titles](Titles)
- [Troubleshooting](Troubleshooting)
