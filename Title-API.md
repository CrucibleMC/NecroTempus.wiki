# Title API

This page documents the title and subtitle model and the server manager that sends it.

## Building a component

`TitleComponent` holds optional title and subtitle elements. Its `fadeIn`, `stay`, and `fadeOut` fields default to `500`, `3500`, and `1000`; Lombok generates getters and setters. Add typed elements with:

| Factory | Result |
| --- | --- |
| `public static TitleElement titleOf(IChatComponent text)` | Creates a `TITLE` element. |
| `public static TitleElement subtitleOf(IChatComponent text)` | Creates a `SUBTITLE` element. |

Then use `public void addElement(TitleElement element)`, `public boolean hasElement(TitleType type)`, and `public TitleElement getElement(TitleType type)`. `TitleType` contains `TITLE` and `SUBTITLE`. `public NBTTagCompound toNbt()` and `public static TitleComponent fromCompound(NBTTagCompound tagCompound)` serialize and restore the component.

`TitleElement` exposes its text and type with generated getters and serializes through `public NBTTagCompound toNbt()`; `public static TitleElement fromCompound(NBTTagCompound tagCompound)` reconstructs it. `public static TitleType of(String name)` matches a type case-insensitively and returns `TITLE` for an unknown value.

## Sending and removing

The private static manager field has generated `TitleComponent.getTitleManager()` and `TitleComponent.setTitleManager(TitleManager)` accessors. `TitleManager` exposes:

| Public method | Behavior |
| --- | --- |
| `public void set(HashSet<UUID> players, TitleComponent tab)` | Sends the component to each online player in the set. |
| `public void remove(HashSet<UUID> players)` | Sends the remove packet to each online player in the set. |

The manager resolves each UUID to an online server player and skips UUIDs that are not online. These calls send a title packet to each resolved player.

## See also

- [Titles](Titles)
- [Server API](Server-API)
- [Source evidence](Source-evidence)
