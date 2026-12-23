[Mobs](Mobs) › [Passive Mobs](Passive-Mobs) › Hoppleshroom

<img src="https://github.com/user-attachments/assets/8242721b-5baa-4bcb-9cca-3728b71540b8" width="100%" alt="Hoppleshroom">

Hoppleshrooms are little mushrooms that come in 12 different colours. They hop around mushroom and fungus biomes making a squeaky sound and spreading a dusting of spores behind them, and these spores have a chance to grow a mushroom.

## Behaviour

- Each landing has a 1 in 40 chance to plant a mushroom or fungus matching the hoppleshroom's colour, if there is room: black, blue, brown, cyan, green, orange, purple, red, white or yellow mushroom, or crimson or warped fungus.
- Fall damage is reduced by 12 points.
- On Java Edition they currently can't be bred.

## 3D model

<table>
<tr><th>Front right</th><th>Back left</th><th>Rotating</th></tr>
<tr><td align="center"><img src="images/mobs/hoppleshroom-front-right.png" width="260" alt="Hoppleshroom, front right"></td><td align="center"><img src="images/mobs/hoppleshroom-back-left.png" width="260" alt="Hoppleshroom, back left"></td><td align="center"><img src="images/mobs/hoppleshroom-spin.png" width="260" alt="Hoppleshroom, rotating"></td></tr>
</table>

### Variants

<table>
<tr><td align="center"><img src="images/mobs/hoppleshroom-red.png" width="180" alt="Hoppleshroom, Red"><br><sub>Red</sub></td><td align="center"><img src="images/mobs/hoppleshroom-orange.png" width="180" alt="Hoppleshroom, Orange"><br><sub>Orange</sub></td><td align="center"><img src="images/mobs/hoppleshroom-yellow.png" width="180" alt="Hoppleshroom, Yellow"><br><sub>Yellow</sub></td><td align="center"><img src="images/mobs/hoppleshroom-green.png" width="180" alt="Hoppleshroom, Green"><br><sub>Green</sub></td></tr>
<tr><td align="center"><img src="images/mobs/hoppleshroom-cyan.png" width="180" alt="Hoppleshroom, Cyan"><br><sub>Cyan</sub></td><td align="center"><img src="images/mobs/hoppleshroom-blue.png" width="180" alt="Hoppleshroom, Blue"><br><sub>Blue</sub></td><td align="center"><img src="images/mobs/hoppleshroom-purple.png" width="180" alt="Hoppleshroom, Purple"><br><sub>Purple</sub></td><td align="center"><img src="images/mobs/hoppleshroom-brown.png" width="180" alt="Hoppleshroom, Brown"><br><sub>Brown</sub></td></tr>
<tr><td align="center"><img src="images/mobs/hoppleshroom-black.png" width="180" alt="Hoppleshroom, Black"><br><sub>Black</sub></td><td align="center"><img src="images/mobs/hoppleshroom-white.png" width="180" alt="Hoppleshroom, White"><br><sub>White</sub></td><td align="center"><img src="images/mobs/hoppleshroom-crimson.png" width="180" alt="Hoppleshroom, Crimson"><br><sub>Crimson</sub></td><td align="center"><img src="images/mobs/hoppleshroom-warped.png" width="180" alt="Hoppleshroom, Warped"><br><sub>Warped</sub></td></tr>
</table>

<p><a href="https://finleyaubin.github.io/ExtraBiomes/?mob=hoppleshroom"><kbd>&nbsp;Pick the colour in the 3D viewer →&nbsp;</kbd></a></p>

## Overview

| | |
|---|---|
| ID | `extrabiomes:hoppleshroom` |
| Category | [Passive Mobs](Passive-Mobs) |
| Health | 4 (2 ♥) |
| Movement speed | 0.3 |
| Follow range | 16 blocks |
| Hitbox | 0.6 wide × 0.8 tall (blocks) |

## Spawning

### ExtraBiomes biomes

| Biome | Group size | Weight |
|---|---:|---:|
| [Fungle Jungle](Fungle-Jungle) | 1–5 | 35 |

### Vanilla biomes

| Biome | Group size | Weight | Through tag |
|---|---:|---:|---|
| <a href="https://minecraft.wiki/w/Crimson_Forest">Crimson Forest</a> | 1–5 | 35 | `#extrabiomes:spawns_hoppleshroom` |
| <a href="https://minecraft.wiki/w/Mushroom_Fields">Mushroom Fields</a> | 1–5 | 35 | `#extrabiomes:spawns_hoppleshroom` |
| <a href="https://minecraft.wiki/w/Warped_Forest">Warped Forest</a> | 1–5 | 35 | `#extrabiomes:spawns_hoppleshroom` |

Spawns are assigned by biome tag, so biomes from other mods in the same tags get them too.

## Drops

Nothing. This mob has no loot table.

## Related items

| | Item | ID |
|:---:|---|---|
| <img src="images/icons/extrabiomes-hoppleshroom_spawn_egg.png" width="48" alt="Hoppleshroom Spawn Egg" title="Hoppleshroom Spawn Egg"> | Hoppleshroom Spawn Egg | `extrabiomes:hoppleshroom_spawn_egg` |

## History

| Date | Edition | Change | Source |
|---|---|---|---|
| 03/11/2022 | Bedrock | Added: The mob first appeared in the Bedrock edition as the Hopping Spore. | [`b66fbdf3a`](https://github.com/finleyaubin/ExtraBiomes/commit/b66fbdf3a) |
| 29/08/2025 | Bedrock | Changed: Renamed from Hopping Spore to Hoppleshroom. | [Bedrock 3.0.0-beta1](Bedrock-3.0#300-beta1) · [`f9cb56383`](https://github.com/finleyaubin/ExtraBiomes/commit/f9cb56383) |
| 06/07/2026 | Bedrock | Fixed: Fixed hoppleshrooms not spawning in the Bedrock edition. | [Bedrock 3.0.0](Bedrock-3.0#300) · [`09cc88a96`](https://github.com/finleyaubin/ExtraBiomes/commit/09cc88a96) |
| 07/07/2026 | Bedrock | Added: Added a glowing variant of the hoppleshroom to its spawns. | [Bedrock 3.0.0](Bedrock-3.0#300) · [`f8abc0990`](https://github.com/finleyaubin/ExtraBiomes/commit/f8abc0990) |
| 30/07/2026 | Java | Ported: Hoppleshrooms arrived in the Java edition as a new mob with their own spawn egg. | [Java 3.10.0-beta-1](Java-3.10#3100-beta-1) · [`88995166f`](https://github.com/finleyaubin/ExtraBiomes/commit/88995166f) |
| 22/08/2026 | Java | Changed: Hoppleshrooms now take 12 less damage from falls. | [`83b9fc9e1`](https://github.com/finleyaubin/ExtraBiomes/commit/83b9fc9e1) |
| 24/08/2026 | Java | Fixed: Fixed how hoppleshrooms hop, so they move by hopping rather than walking. | [Java 3.10.0-beta-3](Java-3.10#3100-beta-3) · [`8cdf4712e`](https://github.com/finleyaubin/ExtraBiomes/commit/8cdf4712e) |
| 26/08/2026 | Java | Changed: Hoppleshroom spawns are now chosen by biome tag, so mushroom biomes from other mods can get them too. | [Java 3.10.0-beta-4](Java-3.10#3100-beta-4) · [`7f82f3000`](https://github.com/finleyaubin/ExtraBiomes/commit/7f82f3000) |
| 23/09/2026 | Java | Added: Hoppleshrooms got their own spawn egg picture in the Java edition. | [`1e094fd80`](https://github.com/finleyaubin/ExtraBiomes/commit/1e094fd80) |

---
_Java Edition. Stats, biomes, drops and weights are read from the mod's files._
