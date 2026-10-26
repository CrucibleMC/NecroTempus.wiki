# Titles

This page explains the timed title and subtitle display sent to a NecroTempus client.

## Display behavior

The client draws a title and optional subtitle around the center of the screen. The title is rendered at four times the base font scale and the subtitle at twice the base font scale. Both use the formatted chat component text and share fade-in, stay, and fade-out timing values.

`TitleComponent` defaults those timing fields to 500, 3500, and 1000; the renderer compares them with elapsed wall-clock milliseconds. A component may contain a title, subtitle, or both. Server code sends or removes a title for a set of player UUIDs through the [Title API](Title-API).

### Captured example

![A title and subtitle appear together at the center of the game screen.](wiki-assets/screenshots/titles.png)

*Captured with a local `TitleComponent` containing both a title and subtitle.*

## Verify

Send a component with a title element and a subtitle element, then check that both appear and fade according to the configured timing values. A component containing only one element displays only that element.

## See also

- [Title API](Title-API)
- [Action bars](Action-Bars)
- [Troubleshooting](Troubleshooting)
