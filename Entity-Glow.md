# Entity glow

This page explains the per-viewer entity outlines and coordinate-volume outlines available through NecroTempus.

## Display behavior

Server code can request a colored outline for an entity or an axis-aligned volume for one viewer. The client removes an outline when told to remove it, clears all glow state on request or disconnect, and expires entries after their duration in ticks. A duration of zero or less is treated as infinite by the client registry.

The client setting `enableEntityGlow` controls the renderer, and `glowOutlineWidth` sets its width from 1 to 4 screen pixels. See the [Glow API](Glow-API) for the exact server methods. Angelica uses a separate GL platform implementation when detected; see [Compatibility](Compatibility).

`glowDebugKey` is documented in source as development-only and defaults to off. It adds local test key bindings; it is not required to use server-driven glow.

## Verify

Call `GlowManager.glow` for an entity visible to the target client, then call `GlowManager.unglow` to remove it. Confirm the outline color and width, and check that the viewer is the player receiving the API call.

## See also

- [Glow API](Glow-API)
- [Configuration](Configuration)
- [Compatibility](Compatibility)
