[Mobs](Mobs) › [Hostile Mobs](Hostile-Mobs) › Giant Tortoise

<img src="https://github.com/user-attachments/assets/e34a1293-ae86-485e-900b-a15aaeed3ab7" width="100%" alt="Giant Tortoise">

The giant tortoise is a very tough mob to encounter, especially in the early game, so be careful when in the [jungles](https://minecraft.wiki/w/Jungle). It attacks by charging into you, using its sharp shell to do damage.

## Behaviour

- Attacks players, iron golems, snow golems and wardens on sight.
- Charges at twice its normal speed, hits, backs off and charges again.
- Amphibious: it swims, breathes underwater and isn't pushed by flowing water.
- Lightning damage against it is multiplied by 2,000.

## 3D model

<table>
<tr><th>Front right</th><th>Back left</th><th>Rotating</th></tr>
<tr><td align="center"><img src="images/mobs/giant_tortoise-front-right.png" width="260" alt="Giant Tortoise, front right"></td><td align="center"><img src="images/mobs/giant_tortoise-back-left.png" width="260" alt="Giant Tortoise, back left"></td><td align="center"><img src="images/mobs/giant_tortoise-spin.png" width="260" alt="Giant Tortoise, rotating"></td></tr>
</table>

<p><a href="https://finleyaubin.github.io/ExtraBiomes/?mob=giant_tortoise"><kbd>&nbsp;Spin it yourself in the 3D viewer →&nbsp;</kbd></a></p>

## Overview

| | |
|---|---|
| ID | `extrabiomes:giant_tortoise` |
| Category | [Hostile Mobs](Hostile-Mobs) |
| Health | 70 (35 ♥) |
| Attack damage | 10 |
| Attack knockback | 1.5 |
| Knockback resistance | 80% |
| Movement speed | 0.3 |
| Follow range | 25 blocks |
| Hitbox | 1.6 wide × 1 tall (blocks) |

## Spawning

### ExtraBiomes biomes

| Biome | Group size | Weight |
|---|---:|---:|
| [Deep Dark Green](Deep-Dark-Green) | 1–2 | 15 |
| [Floating Jungle](Floating-Jungle) | 1–2 | 15 |
| [Fungle Jungle](Fungle-Jungle) | 1–2 | 15 |
| [Jungle Marsh](Jungle-Marsh) | 1–2 | 15 |
| [Jungle Pillars](Jungle-Pillars) | 1–2 | 15 |
| [Lush Mesa](Lush-Mesa) | 1–2 | 15 |
| [Lush Mesa Bryce](Lush-Mesa-Bryce) | 1–2 | 15 |

### Vanilla biomes

| Biome | Group size | Weight | Through tag |
|---|---:|---:|---|
| <a href="https://minecraft.wiki/w/Bamboo_Jungle">Bamboo Jungle</a> | 1–2 | 15 | `#minecraft:is_jungle` |
| <a href="https://minecraft.wiki/w/Jungle">Jungle</a> | 1–2 | 15 | `#minecraft:is_jungle` |
| <a href="https://minecraft.wiki/w/Sparse_Jungle">Sparse Jungle</a> | 1–2 | 15 | `#minecraft:is_jungle` |

Spawns are assigned by biome tag, so biomes from other mods in the same tags get them too.

## Drops

| | Item | Amount | Chance | Looting |
|:---:|---|---:|---|---|
| <a href="https://minecraft.wiki/w/Turtle_Scute"><img src="images/icons/minecraft-turtle_scute.png" width="48" alt="Turtle Scute" title="Turtle Scute"></a> | <a href="https://minecraft.wiki/w/Turtle_Scute">Turtle Scute</a> | 0–1 | Always | +0–1 per level |

## Related items

| | Item | ID |
|:---:|---|---|
| <img src="images/icons/extrabiomes-giant_tortoise_spawn_egg.png" width="48" alt="Giant Tortoise Spawn Egg" title="Giant Tortoise Spawn Egg"> | Giant Tortoise Spawn Egg | `extrabiomes:giant_tortoise_spawn_egg` |

## History

| Date | Edition | Change | Source |
|---|---|---|---|
| 2022-11-03 | Bedrock | Added: The giant tortoise first appeared in the Bedrock addon. | [`4bb9556e7`](https://github.com/finleyaubin/ExtraBiomes/commit/4bb9556e7) |
| 2026-07-07 | Bedrock | Fixed: Giant tortoises now grow up and breed correctly in the Bedrock version (Bedrock 3.0.0). | [Bedrock 3.0.0](Bedrock-3.0#300) · [`f8abc0990`](https://github.com/finleyaubin/ExtraBiomes/commit/f8abc0990) |
| 2026-07-30 | Java | Ported: The giant tortoise was ported to the Java version as a hostile mob that drops scutes (Java 3.10.0 beta 1). | [Java 3.10.0-beta-1](Java-3.10#3100-beta-1) · [`88995166f`](https://github.com/finleyaubin/ExtraBiomes/commit/88995166f) |
| 2026-08-02 | Java | Changed: The Java giant tortoise got a reworked charge attack and new animations. | [`3ed54d249`](https://github.com/finleyaubin/ExtraBiomes/commit/3ed54d249) |
| 2026-08-03 | Java | Fixed: Fixed the Java giant tortoise's charge and the way its shell rolls (Java 3.10.0 beta 3). | [Java 3.10.0-beta-3](Java-3.10#3100-beta-3) · [`22a45fca5`](https://github.com/finleyaubin/ExtraBiomes/commit/22a45fca5) |
| 2026-08-22 | Java | Changed: On Java, giant tortoises now attack iron golems, snow golems and wardens on sight, and take 2,000 times the damage from lightning. | [`83b9fc9e1`](https://github.com/finleyaubin/ExtraBiomes/commit/83b9fc9e1) |
| 2026-08-22 | Java | Fixed: Fixed giant tortoises spawning incorrectly in jungles on Fabric. | [`710d7ad35`](https://github.com/finleyaubin/ExtraBiomes/commit/710d7ad35) |
| 2026-09-21 | Java | Changed: Giant tortoise spawn eggs in the Java version now use their own artwork. | [`f088a7218`](https://github.com/finleyaubin/ExtraBiomes/commit/f088a7218) |
| 2026-10-01 | Bedrock | Changed: Giant tortoise spawn eggs in the Bedrock version now use the same custom artwork as Java. | [`e27f7ef8a`](https://github.com/finleyaubin/ExtraBiomes/commit/e27f7ef8a) |

---
_Java Edition. Stats, biomes, drops and weights are read from the mod's files._
