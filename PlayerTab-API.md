# PlayerTab API

This page documents the custom player-list model, cell fields, and packet manager.

## PlayerTab model

`PlayerTab` stores:

| Field | Type | Meaning |
| --- | --- | --- |
| `cellList` | `List<TabCell>` | Rows rendered in the custom player list. |
| `drawPlayerHeads` | `boolean` | Requests player heads for cells. The client config can still disable them. |
| `header` | `IChatComponent` | Optional header. |
| `footer` | `IChatComponent` | Optional footer. |

Lombok generates a public no-argument constructor, a public all-arguments constructor `PlayerTab(List<TabCell> cellList, boolean drawPlayerHeads, IChatComponent header, IChatComponent footer)`, getters, and setters. `public NBTTagCompound toNbt()` and `public static PlayerTab fromCompound(NBTTagCompound compound)` serialize the list and optional header/footer.

The no-argument constructor leaves `cellList` null. Assign a non-null list before calling `toNbt()`, which iterates the list without a null check.

## TabCell model

`TabCell` has a public all-arguments constructor in this order: `IChatComponent displayName`, `String linkedUserName`, `GameProfile skullProfile`, `boolean displayScore`, `int playerPing`. It has getters for all fields and a setter for `displayName`. Use `public NBTTagCompound toNbt()` and `public static TabCell fromNBT(NBTTagCompound tagCompound)` for serialization.

The fields provide the display text, optional linked profile/skin, whether to display a score, and the ping value. The client renderer caps the custom list at 80 cells.

## Manager

`PlayerTabManager` exposes:

| Public method | Behavior |
| --- | --- |
| `public void set(HashSet<UUID> players, PlayerTab tab)` | Sends the custom tab to each online player in the set. |
| `public void remove(HashSet<UUID> players)` | Sends the remove packet to each online player in the set. |
| `public static PlayerTabManager commonInstance()` | Returns a new manager instance. |

The manager resolves each UUID to an online server player, skips missing players, and sends the corresponding packet. The private static manager field has generated `PlayerTab.getPlayerTabManager()` and `PlayerTab.setPlayerTabManager(PlayerTabManager)` accessors.

## See also

- [Player list](Player-List)
- [Server API](Server-API)
- [Source evidence](Source-evidence)
