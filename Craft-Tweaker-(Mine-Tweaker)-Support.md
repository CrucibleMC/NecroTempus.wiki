# Craft Tweaker (Mine Tweaker)

### With the *customize* method, you can add a BossBar customization filter.
When the client is going to render a boss, and it is of the filtered type, it will use the defined style instead of the default one, so you can change the bars for certain types of mobs, different from the default pink one.

### Method

```Java
import necrotempus.crafttweaker.BossBar;
```

```Js
BossBar.customize("entity.boss.class.name", "flat | notched_6 | notched_10 | notched_12 | notched_20 | none", int_rgb_color);
```
### Examples
```JS
BossBar.customize("twilightforest.entity.boss.EntityTFNaga", "notched_6", 39244);
```

![image](https://github.com/CrucibleMC/NecroTempus/assets/26889025/224f4d33-2bac-432c-97ff-c8faf3c3eaf1)

```JS
BossBar.customize("twilightforest.entity.boss.EntityTFUrGhast", "notched_10", 16764108);
```
![image](https://github.com/CrucibleMC/NecroTempus/assets/26889025/fa622c91-a0f0-4a2e-aad6-c41e01b362e0)

```JS
BossBar.customize("twilightforest.entity.boss.EntityTFHydra", "notched_12", 19609);
```
![image](https://github.com/CrucibleMC/NecroTempus/assets/26889025/e8eaa82a-cf4f-4947-921e-11055a823ea1)

# Glyph System

```Java
import necrotempus.crafttweaker.Glyph;
```

```TS
Glyph.register(<char>, <resource location>, <horizontal padding>, <vertical padding>, <width>, <height>);
Glyph.register(<char>, <resource location>, <horizontal padding>, <vertical padding>, <width>, <height>, ["NONE | VERTICALLY | CONTAINS"]);
Glyph.register(<char>, <resource location>, <horizontal padding>, <vertical padding>, <width>, <height>, ["NONE | VERTICALLY | CONTAINS"], [Char Width]);
Glyph.unregister(<char>);
```

### Example
```Java
import necrotempus.crafttweaker.Glyph;

Glyph.register('\u2150', "minecraft:textures/items/apple.png", 20, 72, 64, 64);
Glyph.register('\u2151', "minecraft:textures/items/boat.png", 20, 72, 64, 64, "NONE");
Glyph.register('\u2152', "necrotempus:glyphs/assets/trade.png", 8, 12, 256, 256, "NONE", 0);
Glyph.unregister('\u1f7f');
```

![image](https://github.com/CrucibleMC/NecroTempus/assets/26889025/91d91952-8e4b-4b0c-8be1-3d127b0f8ca7)
![image](https://github.com/CrucibleMC/NecroTempus/assets/26889025/bd045ae0-d284-4c3a-9014-0142ab581776)
![image](https://github.com/CrucibleMC/NecroTempus/assets/26889025/46180f1d-3526-4bf7-b23b-9f1125bd94a6)


