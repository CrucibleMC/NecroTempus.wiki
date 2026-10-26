# Glow API

This page documents the server-side methods for setting and clearing viewer-specific glow outlines.

## Methods

All methods accept an `EntityPlayerMP` viewer and send the packet only when the viewer is non-null.

| Method | Behavior |
| --- | --- |
| `static void glow(EntityPlayerMP viewer, int entityId, int rgb, int durationTicks)` | Sets one entity outline. |
| `static void unglow(EntityPlayerMP viewer, int entityId)` | Removes one entity outline. |
| `static void glowVolume(EntityPlayerMP viewer, int volumeId, double minX, double minY, double minZ, double maxX, double maxY, double maxZ, int rgb, int durationTicks)` | Sets a coordinate-volume outline. |
| `static void unglowVolume(EntityPlayerMP viewer, int volumeId)` | Removes one volume outline. |
| `static void clear(EntityPlayerMP viewer)` | Clears all glow state for the viewer. |

Entity IDs identify individual outlines. Volume IDs identify coordinate boxes. The registry treats a duration of zero or less as infinite; positive durations are counted in ticks. Use RGB integer values for `rgb`.

## Example

Call `glow` from server code that already has the intended viewer and entity:

```java
import io.github.cruciblemc.necrotempus.api.glow.GlowManager;
import net.minecraft.entity.player.EntityPlayerMP;

public class GlowExample {
    public void showOutline(EntityPlayerMP viewer, int entityId) {
        GlowManager.glow(viewer, entityId, 0x44AAFF, 100);
    }
}
```

Call `showOutline` with the player who should see the outline and the target entity's ID. `100` is a duration of 100 ticks. Call `unglow` with the same viewer and entity ID to remove the outline, or `clear(viewer)` to remove all glow state for that player.

## See also

- [Entity glow](Entity-Glow)
- [Server API](Server-API)
- [Source evidence](Source-evidence)
