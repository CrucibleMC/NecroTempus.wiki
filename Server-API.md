# Server API

This page indexes NecroTempus's public Java APIs for server-driven client interfaces.

## API areas

- [Action bars](ActionBar-API) — send or remove a timed action-bar message.
- [Boss bars](BossBar-API) — create bars and manage their viewers and state.
- [Titles](Title-API) — send or remove a title component.
- [Player tabs](PlayerTab-API) — send or remove custom player-list data.
- [Entity glow](Glow-API) — send viewer-specific entity or volume outlines.

The APIs use Minecraft 1.7.10 types such as `IChatComponent`, `NBTTagCompound`, and `EntityPlayerMP`. Manager calls that accept recipients use `HashSet<UUID>` unless a page says otherwise. Server-side calls send packets to NecroTempus clients; clients need the mod to render the feature.

API pages record signatures and data behavior. For configuration and in-game behavior, see [Features](Features).

## See also

- [Installation](Installation)
- [Features](Features)
- [Compatibility](Compatibility)
- [Source evidence](Source-evidence)
