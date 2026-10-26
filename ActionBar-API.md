# ActionBar API

This page documents the public Java model and manager for sending action-bar messages.

## Model

`ActionBar` has the constructor `ActionBar(int time, IChatComponent text)` and Lombok-generated getters and setters for these fields:

| Field | Type | Notes |
| --- | --- | --- |
| `time` | `int` | Forwarded to Forge's action-bar display counter; source does not define a range or user-facing unit. |
| `text` | `IChatComponent` | Message component; serialization stores only unformatted text. |

Serialization methods:

- `public NBTTagCompound toNbt()` writes `time` and `text`.
- `public static ActionBar fromCompound(NBTTagCompound tagCompound)` reads those fields and reconstructs the text as `ChatComponentText`.

## Manager

The private static manager field has generated `ActionBar.getActionBarManager()` and `ActionBar.setActionBarManager(ActionBarManager)` accessors. Its manager exposes:

| Public method | Behavior |
| --- | --- |
| `public void set(HashSet<UUID> players, ActionBar tab)` | Sends the action bar to each online player in the set. |
| `public void remove(HashSet<UUID> players)` | Sends the remove packet to each online player in the set. |

Each UUID is resolved to an online server player; missing players are skipped.

Use Minecraft 1.7.10 types and include `java.util.HashSet` and `java.util.UUID` when importing the API. `time` is passed directly to the Forge overlay counter, so consult the implementation before relying on a duration conversion.

## See also

- [Action bars](Action-Bars)
- [Server API](Server-API)
- [Source evidence](Source-evidence)
