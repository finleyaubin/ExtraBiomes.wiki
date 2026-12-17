[Mobs](Mobs) › [Hostile Mobs](Hostile-Mobs) › Harpy

<img src="https://github.com/user-attachments/assets/5958faac-e056-458a-8a1a-0d38fe74f170" width="100%" alt="Harpy">

The harpy is a flying mob that attacks by throwing razor feathers at you. Razor feathers are a throwing-knife-like weapon which deals a moderate amount of damage when they hit. Harpies can drop razor feathers, which are thrown on use like a snowball, can be picked up where they land, and can be upgraded to diamond and netherite versions.

## Behaviour

- Throws a <a href="Tools-and-Armour#razor-feather">Razor Feather</a> (4 damage) about every 2 seconds, from up to 15 blocks away.
- Attacks players, iron golems, snow golems and phantoms. Phantoms attack harpies back.
- Takes no fall damage.
- **Spawning:** only at Y 192 or higher, in any light level. Besides normal biome spawning, the mod makes its own spawn attempts on high terrain near players, keeping harpies at least 64 blocks apart.
- **Sky City:** the Sky City's tower contains harpy spawners. See [Structures](Structures).

## 3D model

<table>
<tr><th>Front right</th><th>Back left</th><th>Rotating</th></tr>
<tr><td align="center"><img src="images/mobs/harpy-front-right.png" width="260" alt="Harpy, front right"></td><td align="center"><img src="images/mobs/harpy-back-left.png" width="260" alt="Harpy, back left"></td><td align="center"><img src="images/mobs/harpy-spin.png" width="260" alt="Harpy, rotating"></td></tr>
</table>

<p><a href="https://finleyaubin.github.io/ExtraBiomes/?mob=harpy"><kbd>&nbsp;Spin it yourself in the 3D viewer →&nbsp;</kbd></a></p>

## Overview

| | |
|---|---|
| ID | `extrabiomes:harpy` |
| Category | [Hostile Mobs](Hostile-Mobs) |
| Health | 15 (7.5 ♥) |
| Movement speed | 0.25 |
| Flying speed | 0.6 |
| Follow range | 64 blocks |
| Hitbox | 2 wide × 2 tall (blocks) |

## Spawning

### ExtraBiomes biomes

Every ExtraBiomes biome. Group size 1, weight 50.

### Vanilla biomes

Every vanilla Overworld biome. Group size 1, weight 50.

## Drops

| | Item | Amount | Chance | Looting |
|:---:|---|---:|---|---|
| <a href="Tools-and-Armour#razor-feather"><img src="images/icons/extrabiomes-razor_feather.png" width="48" alt="Razor Feather" title="Razor Feather"></a> | <a href="Tools-and-Armour#razor-feather">Razor Feather</a> | 0–1 | 67% of each roll | +0–3 per level |
| <a href="https://minecraft.wiki/w/Gold_Ingot"><img src="images/icons/minecraft-gold_ingot.png" width="48" alt="Gold Ingot" title="Gold Ingot"></a> | <a href="https://minecraft.wiki/w/Gold_Ingot">Gold Ingot</a> | 0–1 | 33% of each roll | +0–1 per level |

The table is rolled 2 times, and each roll picks one of the items above.

## Related items

| | Item | ID |
|:---:|---|---|
| <a href="Tools-and-Armour#razor-feather"><img src="images/icons/extrabiomes-razor_feather.png" width="48" alt="Razor Feather" title="Razor Feather"></a> | <a href="Tools-and-Armour#razor-feather">Razor Feather</a> | `extrabiomes:razor_feather` |
| <a href="Tools-and-Armour#diamond-razor-feather"><img src="images/icons/extrabiomes-diamond_razor_feather.png" width="48" alt="Diamond Razor Feather" title="Diamond Razor Feather"></a> | <a href="Tools-and-Armour#diamond-razor-feather">Diamond Razor Feather</a> | `extrabiomes:diamond_razor_feather` |
| <a href="Tools-and-Armour#netherite-razor-feather"><img src="images/icons/extrabiomes-netherite_razor_feather.png" width="48" alt="Netherite Razor Feather" title="Netherite Razor Feather"></a> | <a href="Tools-and-Armour#netherite-razor-feather">Netherite Razor Feather</a> | `extrabiomes:netherite_razor_feather` |
| <img src="images/icons/extrabiomes-harpy_spawn_egg.png" width="48" alt="Harpy Spawn Egg" title="Harpy Spawn Egg"> | Harpy Spawn Egg | `extrabiomes:harpy_spawn_egg` |

See [Recipes](Recipes) for how to make them.

## History

| Date | Edition | Change | Source |
|---|---|---|---|
| 2022-11-03 | Bedrock | Added: The harpy first appeared in the Bedrock edition. | [`174042291`](https://github.com/finleyaubin/ExtraBiomes/commit/174042291) |
| 2026-07-30 | Java | Ported: The harpy was brought over to the Java edition with its own model and renderer. | [`88995166f`](https://github.com/finleyaubin/ExtraBiomes/commit/88995166f) |
| 2026-08-22 | Java | Changed: Phantoms now swoop at harpies as well as players, as they do in the Bedrock edition. | [`0b56236b1`](https://github.com/finleyaubin/ExtraBiomes/commit/0b56236b1) |
| 2026-08-26 | Java | Changed: Harpies now spawn from a fixed height of 192 blocks up, instead of being tied to the top of the terrain. | [`7f82f3000`](https://github.com/finleyaubin/ExtraBiomes/commit/7f82f3000) |
| 2026-08-28 | Java | Fixed: Fixed harpies not spawning in the Java edition; they now appear high in the sky near players. | [`2c83294d0`](https://github.com/finleyaubin/ExtraBiomes/commit/2c83294d0) |
| 2026-09-25 | Java | Changed: The harpy spawn egg got its own custom look instead of a plain tinted egg. | [`aeb4bf580`](https://github.com/finleyaubin/ExtraBiomes/commit/aeb4bf580) |
| 2026-10-01 | Bedrock | Changed: The harpy spawn egg got its own custom look in the Bedrock edition too. | [`e27f7ef8a`](https://github.com/finleyaubin/ExtraBiomes/commit/e27f7ef8a) |
| 2026-10-20 | Java | Added: The harpy was listed in the first official Java release, 3.10.0, as a flying mob that throws razor feathers at players. | [Java 3.10.0](Java-3.10#3100) · [`7ad146e4e`](https://github.com/finleyaubin/ExtraBiomes/commit/7ad146e4e) |
| 2026-11-23 | Java | Changed: The harpy's texture gained surface detail so that shaders can light it more realistically. | [`d67d7abcb`](https://github.com/finleyaubin/ExtraBiomes/commit/d67d7abcb) |

---
_Java Edition. Stats, biomes, drops and weights are read from the mod's files._
