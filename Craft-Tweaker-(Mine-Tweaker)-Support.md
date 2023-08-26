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
