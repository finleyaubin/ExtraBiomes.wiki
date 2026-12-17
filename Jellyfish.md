[Mobs](Mobs) › [Water Mobs](Water-Mobs) › Jellyfish

<img src="https://github.com/user-attachments/assets/e95fa1db-a385-4aa9-8685-3cbee10705ab" width="100%" alt="Jellyfish">

Jellyfish spawn in <a href="Jellyfish-Fields">Jellyfish Fields</a>, and less commonly wash up on [beaches](https://minecraft.wiki/w/Beach). They come in 2 colours, pink and purple. Getting near one can cause it to sting you, and you can catch it in a <a href="Tools-and-Armour#jellyfishing-net">Jellyfishing Net</a>, or click it with a glass bottle to get a bottle of jellyfish jam.

## Behaviour

- **Sting:** every half second, players and hostile mobs touching a jellyfish take 2 damage and get Poison for 10 seconds.
- **Jam:** using a glass bottle on a jellyfish gives a <a href="Food#bottle-of-jellyfish-jam">Bottle Of Jellyfish Jam</a>. That jellyfish can't be milked again for 30 seconds.
- **Catching:** using an empty <a href="Tools-and-Armour#jellyfishing-net">Jellyfishing Net</a> on a jellyfish picks it up.
- **On land:** a jellyfish out of water slowly flattens and turns grey. It doesn't suffocate.
- **Beach spawns:** only between Y 62 and 64, with water within 5 blocks, and only 2% of otherwise valid attempts succeed.
- Jellyfish can't be leashed.

## 3D model

<table>
<tr><th>Front right</th><th>Back left</th><th>Rotating</th></tr>
<tr><td align="center"><img src="images/mobs/jellyfish-front-right.png" width="260" alt="Jellyfish, front right"></td><td align="center"><img src="images/mobs/jellyfish-back-left.png" width="260" alt="Jellyfish, back left"></td><td align="center"><img src="images/mobs/jellyfish-spin.png" width="260" alt="Jellyfish, rotating"></td></tr>
</table>

### Variants

<table>
<tr><td align="center"><img src="images/mobs/jellyfish-pink.png" width="180" alt="Jellyfish, Pink"><br><sub>Pink</sub></td><td align="center"><img src="images/mobs/jellyfish-purple.png" width="180" alt="Jellyfish, Purple"><br><sub>Purple</sub></td></tr>
</table>

<p><a href="https://finleyaubin.github.io/ExtraBiomes/?mob=jellyfish"><kbd>&nbsp;Pick the colour in the 3D viewer →&nbsp;</kbd></a></p>

## Overview

| | |
|---|---|
| ID | `extrabiomes:jellyfish` |
| Category | [Water Mobs](Water-Mobs) |
| Health | 6 (3 ♥) |
| Movement speed | 0.15 |
| Hitbox | 0.8 wide × 1 tall (blocks) |

## Spawning

### ExtraBiomes biomes

| Biome | Group size | Weight |
|---|---:|---:|
| [Grand Oasis](Grand-Oasis) | 1 | 5 |
| [Jellyfish Fields](Jellyfish-Fields) | 3–8 | 25 |
| [Tropical Island](Tropical-Island) | 1 | 5 |

### Vanilla biomes

| Biome | Group size | Weight | Through tag |
|---|---:|---:|---|
| <a href="https://minecraft.wiki/w/Beach">Beach</a> | 1 | 5 | `#minecraft:is_beach` |
| <a href="https://minecraft.wiki/w/Snowy_Beach">Snowy Beach</a> | 1 | 5 | `#minecraft:is_beach` |

Spawns are assigned by biome tag, so biomes from other mods in the same tags get them too.

## Drops

Nothing. This mob has no loot table.

## Related items

| | Item | ID |
|:---:|---|---|
| <a href="Tools-and-Armour#jellyfishing-net"><img src="images/icons/extrabiomes-jellyfishing_net_empty.png" width="48" alt="Jellyfishing Net" title="Jellyfishing Net"></a> | <a href="Tools-and-Armour#jellyfishing-net">Jellyfishing Net</a> | `extrabiomes:jellyfishing_net_empty` |
| <a href="Tools-and-Armour#jellyfish-in-a-jellyfishing-net"><img src="images/icons/extrabiomes-jellyfishing_net_full.png" width="48" alt="Jellyfish In A Jellyfishing Net" title="Jellyfish In A Jellyfishing Net"></a> | <a href="Tools-and-Armour#jellyfish-in-a-jellyfishing-net">Jellyfish In A Jellyfishing Net</a> | `extrabiomes:jellyfishing_net_full` |
| <a href="Food#bottle-of-jellyfish-jam"><img src="images/icons/extrabiomes-jellyfish_jam_bottle.png" width="48" alt="Bottle Of Jellyfish Jam" title="Bottle Of Jellyfish Jam"></a> | <a href="Food#bottle-of-jellyfish-jam">Bottle Of Jellyfish Jam</a> | `extrabiomes:jellyfish_jam_bottle` |
| <img src="images/icons/extrabiomes-jellyfish_spawn_egg.png" width="48" alt="Jellyfish Spawn Egg" title="Jellyfish Spawn Egg"> | Jellyfish Spawn Egg | `extrabiomes:jellyfish_spawn_egg` |

See [Recipes](Recipes) for how to make them.

## History

| Date | Edition | Change | Source |
|---|---|---|---|
| 2022-11-03 | Bedrock | Added: Jellyfish were added to the Bedrock addon, along with the <a href="Tools-and-Armour#jellyfishing-net">Jellyfishing Net</a> and the Bottle of Jellyfish Jam. | [`174042291`](https://github.com/finleyaubin/ExtraBiomes/commit/174042291) |
| 2026-07-09 | Bedrock | Fixed: Fixed bugs with the <a href="Tools-and-Armour#jellyfishing-net">Jellyfishing Net</a> and the Bottle of Jellyfish Jam. | [Bedrock 3.0.0-beta-2](Bedrock-3.0#300-beta-2) |
| 2026-07-17 | Bedrock | Changed: Jellyfish that end up on land now shrivel and turn grey instead of dying, can be brought back by putting them in water, and can wash up on beaches. | [Bedrock 3.1.0-beta-1](Bedrock-3.1#310-beta-1) · [`7a4852f5e`](https://github.com/finleyaubin/ExtraBiomes/commit/7a4852f5e) |
| 2026-08-28 | Java | Ported: Jellyfish came to the Java mod in version 3.10.0 beta 1, alongside the other ported mobs. | [Java 3.10.0-beta-1](Java-3.10#3100-beta-1) |
| 2026-09-08 | Java | Changed: On beaches, jellyfish now wash up onto the sand instead of appearing in the water, and no longer take drowning damage while stranded there. | [Java 3.10.0-beta-7](Java-3.10#3100-beta-7) |
| 2026-09-10 | Bedrock | Changed: Jellyfish no longer spawn on stony shores. | [Bedrock 3.1.0-beta-3](Bedrock-3.1#310-beta-3) · [`60fc8c793`](https://github.com/finleyaubin/ExtraBiomes/commit/60fc8c793) |
| 2026-10-03 | Java | Changed: Jellyfish now actually spawn in <a href="Jellyfish-Fields">Jellyfish Fields</a>, in the same numbers as piranhas, and stay rare on beaches. | [Java 3.10.0-beta-10](Java-3.10#3100-beta-10) |
| 2026-10-05 | Java | Changed: Jellyfish on beaches now only appear between heights 62 and 64, and within 5 blocks of water, instead of anywhere on the sand. | [Java 3.10.0-beta-11](Java-3.10#3100-beta-11) |
| 2026-10-10 | Bedrock | Changed: Jellyfish on beaches only appear between heights 62 and 64, so they wash up at the water's edge. | [Bedrock 3.1.0-beta-4](Bedrock-3.1#310-beta-4) · [`78464becd`](https://github.com/finleyaubin/ExtraBiomes/commit/78464becd) |
| 2026-10-12 | Java | Fixed: Fixed jellyfish drowning; a bug had made them die after washing up on beaches, and they can breathe underwater again. | [Java 3.10.0-beta-12](Java-3.10#3100-beta-12) · [`aff6127cc`](https://github.com/finleyaubin/ExtraBiomes/commit/aff6127cc) |
| 2026-10-26 | Java | Changed: Jellyfish Jam now cures poison instead of giving it to you, matching Bedrock. | [Java 3.20.0-beta-1](Java-3.20#3200-beta-1) · [`2048f5f8c`](https://github.com/finleyaubin/ExtraBiomes/commit/2048f5f8c) |
| 2026-10-27 | Java | Changed: A jellyfish can't be milked again for 30 seconds after it has been milked, matching Bedrock, and a bottle used during that wait no longer fills with water. | [Java 3.20.0-beta-1](Java-3.20#3200-beta-1) · [`2b5d26722`](https://github.com/finleyaubin/ExtraBiomes/commit/2b5d26722) |

---
_Java Edition. Stats, biomes, drops and weights are read from the mod's files._
