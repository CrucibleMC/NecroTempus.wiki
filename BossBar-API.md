# BossBar API

This page documents the public boss-bar model, factories, state, and viewer manager.

## Creating bars

`BossBar` constructors are private; use one of these public static factories:

| Factory | Return value |
| --- | --- |
| `public static BossBar createBossBar()` | Random UUID and default state. |
| `public static BossBar createBossBar(UUID uuid)` | Supplied UUID and default state. |
| `public static BossBar createBossBar(NBTTagCompound nbtTagCompound)` | State restored from NBT. |
| `public static BossBar createBossBar(UUID uuid, ChatComponentText text, BossBarColor color, BossBarType type, Float percent, boolean isVisible)` | Fully specified bar. |

The no-argument factory creates a random UUID and defaults to empty text, pink, flat, 100% progress, and visible. The UUID-only factory uses the same state with the supplied UUID. The NBT factory reads the serialized state.

`BossBarComponent` is annotated with Lombok `@Data`; it exposes a getter for `uuid` and getters/setters for `text`, `color`, `type`, `percentage`, `isVisible`, and `lazyColor`. It inherits `creationTime` from `TimedElement`, whose initial value is `0`. The bar serializes through `public NBTTagCompound toNbt()`.

The public static `BossBarText.fromDisplayName(IChatComponent displayName)` returns `ChatComponentText` built from the display name's formatted text.

## Colors and styles

`BossBarColor` includes `PINK`, `BLUE`, `RED`, `GREEN`, `YELLOW`, `PURPLE`, `WHITE`, and `LAZY`. Use `intValue()` for its RGB integer and `getIdentifier()` for its identifier. `valueOfString(String)` accepts a built-in identifier case-insensitively, parses a `$`-prefixed integer as a lazy color, and falls back to pink for an unknown identifier. `lazyOf(int)` and `lazyOf(String)` create the custom-color form.

`LAZY` is a shared enum value whose color is mutable: each `lazyOf` call overwrites its stored color. Multiple custom-color bars therefore do not have independent `LAZY` color values.

`BossBarType` includes `FLAT`, `NOTCHED_6`, `NOTCHED_10`, `NOTCHED_12`, `NOTCHED_20`, and `NONE`. `valueOfString(String)` also accepts `solid` as `flat` and `segmented` as `notched`; unknown values fall back to `FLAT`.

## Viewer manager

`BossBar.getBossBarManager()` returns the current `BossBarManager`; `BossBar.setBossBarManager(BossBarManager)` replaces it. The manager's public operations are:

| Method | Behavior |
| --- | --- |
| `public Set<UUID> getPlayers(BossBar bossBar)` | Returns the tracked viewer set, creating it if absent. |
| `public boolean hasPlayer(BossBar bossBar, UUID player)` | Checks whether a viewer is tracked. |
| `public boolean hasPlayers(BossBar bossBar)` | Checks whether any viewers are tracked. |
| `public void addPlayer(UUID player, BossBar bossBar)` | Tracks the viewer and calls the implementation's `add`. |
| `public void removePlayer(UUID player, BossBar bossBar)` | Removes the viewer and calls the implementation's `remove`. |
| `public void removeAllPlayers(BossBar bossBar)` | Clears tracked viewers and calls `remove(BossBar)`. |
| `public final void sync(BossBar bossBar)` | Calls `add` for every tracked viewer. |

Concrete manager implementations provide `public abstract void add(UUID target, BossBar bossBar)`, `public abstract void remove(BossBar bossBar)`, and `public abstract void remove(UUID target, BossBar bossBar)`. `public static BossBarManager commonInstance()` returns a no-op implementation; the server proxy installs the server implementation when the server starts. Bar setters change state locally; use the manager's `sync` or viewer operations to send updates through the active server implementation.

## See also

- [Boss bars](Boss-Bars)
- [CraftTweaker](CraftTweaker)
- [Compatibility](Compatibility)
- [Server API](Server-API)
