# Boss bars

This page explains NecroTempus's server-managed boss bars and its client rendering of vanilla boss displays.

## What is rendered

The client draws managed boss bars near the top of the screen, including their title, color, progress, and style. The client also cancels Minecraft's vanilla boss-health overlay and creates a NecroTempus bar for visible entities that implement `IBossDisplayData`.

Default adapters define styles for the Ender Dragon, Wither, Botania's Gaia Guardian, and CustomNPC's `EntityCustomNpc`. An unmatched boss display uses a pink flat bar. An adapter with type `NONE` suppresses that entity's converted bar.

Server plugins can create and send custom bars through the [BossBar API](BossBar-API). CraftTweaker can register client-side adapters; see [CraftTweaker](CraftTweaker).

### Captured example

![A blue NecroTempus boss bar shows its title, 72 percent fill, and notched style.](wiki-assets/screenshots/boss-bars.png)

*Captured on the local Crucible server with a blue, ten-notch bar at 72 percent.*

## Requirements and verification

Use a compatible NecroTempus client. For a server-managed bar, the server-side caller must add the viewer to the bar and set its visible state. To verify a converted bar, render a supported boss that exposes the vanilla boss display interface.

**TODO:** The source defines the adapter class names but does not publish a tested mod-version compatibility matrix for Botania or CustomNPC.

## See also

- [BossBar API](BossBar-API)
- [CraftTweaker](CraftTweaker)
- [Compatibility](Compatibility)
- [Configuration](Configuration)
