[Mobs](Mobs) › [Passive Mobs](Passive-Mobs) › Tree Frog

<img src="https://github.com/user-attachments/assets/07f860e3-f1e0-49bb-95de-63aee756d5ef" width="100%" alt="Tree Frog">

Treefrogs can be found in [jungle](https://minecraft.wiki/w/Jungle) biomes and their variants, as well as in [swamps](https://minecraft.wiki/w/Swamp) and [mangrove swamps](https://minecraft.wiki/w/Mangrove_Swamp). These mobs are different to normal frogs: they can jump higher, and they drop frog's legs when killed, which can either be cooked or be used to make a frog hat which can be worn by both you and your dog.

## Behaviour

- Gets around by hopping and swims with a breaststroke.
- Fall damage is reduced by 12 points, so hopping is safe but a long drop isn't.

## 3D model

<table>
<tr><th>Front right</th><th>Back left</th><th>Rotating</th></tr>
<tr><td align="center"><img src="images/mobs/treefrog-front-right.png" width="260" alt="Tree Frog, front right"></td><td align="center"><img src="images/mobs/treefrog-back-left.png" width="260" alt="Tree Frog, back left"></td><td align="center"><img src="images/mobs/treefrog-spin.png" width="260" alt="Tree Frog, rotating"></td></tr>
</table>

<p><a href="https://finleyaubin.github.io/ExtraBiomes/?mob=treefrog"><kbd>&nbsp;Spin it yourself in the 3D viewer →&nbsp;</kbd></a></p>

## Overview

| | |
|---|---|
| ID | `extrabiomes:treefrog` |
| Category | [Passive Mobs](Passive-Mobs) |
| Health | 4 (2 ♥) |
| Movement speed | 0.3 |
| Follow range | 16 blocks |
| Hitbox | 0.5 wide × 0.5 tall (blocks) |

## Spawning

### ExtraBiomes biomes

| Biome | Group size | Weight |
|---|---:|---:|
| [Deep Dark Green](Deep-Dark-Green) | 2–3 | 25 |
| [Floating Jungle](Floating-Jungle) | 2–3 | 25 |
| [Fungle Jungle](Fungle-Jungle) | 2–3 | 25 |
| [Jungle Marsh](Jungle-Marsh) | 2–3 | 25 |
| [Jungle Pillars](Jungle-Pillars) | 2–3 | 25 |
| [Lush Mesa](Lush-Mesa) | 2–3 | 25 |
| [Lush Mesa Bryce](Lush-Mesa-Bryce) | 2–3 | 25 |
| [Moorlands](Moorlands) | 2–3 | 25 |
| [Shattered Swamp](Shattered-Swamp) | 2–3 | 25 |

### Vanilla biomes

| Biome | Group size | Weight | Through tag |
|---|---:|---:|---|
| <a href="https://minecraft.wiki/w/Bamboo_Jungle">Bamboo Jungle</a> | 2–3 | 25 | `#minecraft:is_jungle` |
| <a href="https://minecraft.wiki/w/Jungle">Jungle</a> | 2–3 | 25 | `#minecraft:is_jungle` |
| <a href="https://minecraft.wiki/w/Sparse_Jungle">Sparse Jungle</a> | 2–3 | 25 | `#minecraft:is_jungle` |
| <a href="https://minecraft.wiki/w/Mangrove_Swamp">Mangrove Swamp</a> | 2–3 | 25 | `#extrabiomes:is_wetland` |
| <a href="https://minecraft.wiki/w/Swamp">Swamp</a> | 2–3 | 25 | `#extrabiomes:is_wetland` |

Spawns are assigned by biome tag, so biomes from other mods in the same tags get them too.

## Drops

| | Item | Amount | Chance | Looting |
|:---:|---|---:|---|---|
| <a href="Food#frogs-legs"><img src="images/icons/extrabiomes-frogs_legs.png" width="48" alt="Frogs Legs" title="Frogs Legs"></a> | <a href="Food#frogs-legs">Frogs Legs</a> | 0–1 | Always | +0–1 per level |

## Related items

| | Item | ID |
|:---:|---|---|
| <a href="Food#frogs-legs"><img src="images/icons/extrabiomes-frogs_legs.png" width="48" alt="Frogs Legs" title="Frogs Legs"></a> | <a href="Food#frogs-legs">Frogs Legs</a> | `extrabiomes:frogs_legs` |
| <a href="Food#cooked-frogs-legs"><img src="images/icons/extrabiomes-cooked_frogs_legs.png" width="48" alt="Cooked Frogs Legs" title="Cooked Frogs Legs"></a> | <a href="Food#cooked-frogs-legs">Cooked Frogs Legs</a> | `extrabiomes:cooked_frogs_legs` |
| <a href="Tools-and-Armour#frog-helmet"><img src="images/icons/extrabiomes-frog_helmet.png" width="48" alt="Frog Helmet" title="Frog Helmet"></a> | <a href="Tools-and-Armour#frog-helmet">Frog Helmet</a> | `extrabiomes:frog_helmet` |
| <img src="images/icons/extrabiomes-treefrog_spawn_egg.png" width="48" alt="Tree Frog Spawn Egg" title="Tree Frog Spawn Egg"> | Tree Frog Spawn Egg | `extrabiomes:treefrog_spawn_egg` |

See [Recipes](Recipes) for how to make them.

## History

| Date | Edition | Change | Source |
|---|---|---|---|
| 2022-11-03 | Bedrock | Added: Tree Frogs were added to the Bedrock version, hopping around and dropping frog's legs when they are killed. | [`174042291`](https://github.com/finleyaubin/ExtraBiomes/commit/174042291) |
| 2026-07-30 | Java | Ported: Tree Frogs were brought over to the Java version of the mod. | [`88995166f`](https://github.com/finleyaubin/ExtraBiomes/commit/88995166f) |
| 2026-08-22 | Java | Added: Tree Frogs appeared in the first beta of the Java 3.10 release, each with its own spawn egg. | [Java 3.10.0-beta-1](Java-3.10#3100-beta-1) |
| 2026-08-22 | Java | Fixed: Tree Frogs stopped losing health every time they landed from a hop; long falls still hurt them. | [`0b56236b1`](https://github.com/finleyaubin/ExtraBiomes/commit/0b56236b1) |
| 2026-08-24 | Java | Fixed: Tree Frog hopping was fixed in the 3.10 beta 3 update after play testing. | [Java 3.10.0-beta-3](Java-3.10#3100-beta-3) |
| 2026-08-28 | Java | Changed: Tree Frogs now spawn in whichever biomes are tagged as swamp or jungle, so biomes from other mods with those tags get them too. | [Java 3.10.0-beta-4](Java-3.10#3100-beta-4) |
| 2026-09-23 | Bedrock | Changed: The Tree Frog spawn egg got its own picture in the Bedrock version. | [`1e094fd80`](https://github.com/finleyaubin/ExtraBiomes/commit/1e094fd80) |
| 2026-11-15 | Java | Changed: Tree Frogs swim with a breaststroke in the 3.20.0 beta 1 update, surging forward with each kick instead of leaping off the water's surface. | [Java 3.20.0-beta-1](Java-3.20#3200-beta-1) · [`226d44335`](https://github.com/finleyaubin/ExtraBiomes/commit/226d44335) |
| 2026-11-15 | Java | Changed: Tree Frogs can now hop out of water in the 3.20.0 beta 1 update, instead of just bobbing in place. | [Java 3.20.0-beta-1](Java-3.20#3200-beta-1) · [`00b4fa2f1`](https://github.com/finleyaubin/ExtraBiomes/commit/00b4fa2f1) |

---
_Java Edition. Stats, biomes, drops and weights are read from the mod's files._
