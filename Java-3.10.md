[Changelog](Changelog) › [Java Changelog](Java-Changelog) › Java 3.10

## 3.10.0

### ExtraBiomes for Java Edition v3.10.0

**The first official release of ExtraBiomes for Java Edition.** The Java version of the mod has been in development on and off since 2023 so I am very happy to finally have the first non beta release :D
this release has been developed to maintain almost full parity with the bedrock version v3.1.0 (yes this is also supposed to be 3.10.0 but made a typo in the first beta so kept it lmao), yet there are some very minor differences between the 2 platforms.
this changelog is a brief overview of the whole java mod :) 

#### Supported versions and Requirements
- Minecraft 1.20.1, 1.20.2, 1.20.4, 1.20.6, 1.21.1, 1.21.3, 1.21.4, 1.21.5, 1.21.8, 1.21.10, 1.21.11, 26.1.2, 26.2 or 26.3.
- Fabric (every version), NeoForge (1.20.2 and up) or Forge (1.20.1 and 1.20.2).
- Required mods: [TerraBlender](https://modrinth.com/mod/terrablender), [Architectury API](https://modrinth.com/mod/architectury-api) and [GeckoLib](https://modrinth.com/mod/geckolib), plus [Fabric API](https://modrinth.com/mod/fabric-api) on Fabric.
- Optional: [Create](https://modrinth.com/mod/create), which gives <a href="The-Netherlands">The Netherlands</a>' windmill moving parts.

#### Biomes
26 new overworld biomes.

##### Highlights
<img width="100%" alt="Floating Jungle" src="https://github.com/user-attachments/assets/f7444b19-aa3d-4de9-b55b-48d787fe475e" />

- **<a href="Floating-Jungle">Floating Jungle</a>:** a jungle on the world's tallest peaks, with sky islands hanging 28 to 60 blocks above them. Islands have vines, roots and waterfalls trailing from their undersides, and some are joined by giant log canopy bridges. The rarest archipelago has an overgrown ruin around a chest of loot, and one rare island carries a vanilla jungle temple. Colossal jungle trees, 100 to 130 blocks tall, rise from the peaks.
- **Glacier:** an enormous block of ice stretching down to bedrock.
  - Underground, the caves are geothermal. They have basalt-lined lava pools, lavafalls, glowing magma veins, deep blue ice, snow and basalt pillars, meltwater pools and frozen lakes. Chests are sealed inside blocks of ice, and snow golems spawn deep down.
  - On the surface there are crevasses with snow bridges, and meltwater streams ending in plunge pools, some with geysers of potent sulfur (26.2 and up). Streams can sink into shafts that bore down through the ice into large chambers. The water is a clear pale blue.
  - It rains instead of snows, so surface water doesn't freeze.
- **<a href="The-Netherlands">The Netherlands</a>:** tulip fields, wheat fields and windmills on the surface, with a mini Nether underneath. The netherrack runs down to bedrock, with basalt, blackstone and its own nether ores. **<a href="The-Netherlands-Mutated">The Netherlands Mutated</a>** swaps the tulips for wheat fields.
- **Sky City (structure):** a floating city above the mountains, see [Structures](#structures).

##### Surface biomes
<img width="100%" alt="Jungal Pillars" src="https://github.com/user-attachments/assets/2cc2b2f7-82bb-46de-b193-0e9303086b26" />
- **<a href="Charred-Forest">Charred Forest</a>** A burnt forest biome with petrified trees, some smoke and fire, plus a thick smokey fog in the air.
- **<a href="Cold-Mesa">Cold Mesa</a>:** a mesa in a cooler climate, with the underground mesa generating beneath it. **<a href="Cold-Mesa-Plateau">Cold Mesa Plateau</a>** is its eroded mountain form, and **<a href="Cold-Mesa-Bryce">Cold Mesa Bryce</a>** adds Bryce pillars.
- **<a href="Deep-Dark-Forest">Deep Dark Forest</a>:** a forest corrupted by sculk.
- **<a href="Desert-Bryce">Desert Bryce</a>:** a desert with towering Bryce pillars.
- **<a href="Fungle-Jungle">Fungle Jungle</a>:** a jungle that has met a mushroom island, with mycelium, new mushrooms and hoppleshrooms.
- **<a href="Future-Desert">Future Desert</a>:** a very rare desert of white concrete "sand" and little futuristic trees.
- **<a href="Grand-Oasis">Grand Oasis</a>:** a desert with streaks of red sand, lots of palm trees, hidden treasure and the bones of giants.
- **<a href="Jellyfish-Fields">Jellyfish Fields</a>:** a mossy sea floor with custom coral structures and sea pickles, home to jellyfish.
- **<a href="Jungle-Marsh">Jungle Marsh</a>** A swampy jungle biome.
- **<a href="Jungle-Pillars">Jungle Pillars</a>:** a jungle with huge stone pillars covered in vegetation and weathered with moss, vines and varied stone.
- **<a href="Lush-Mesa">Lush Mesa</a>:** a mesa humid enough for jungle to spread over its lower sections. **<a href="Lush-Mesa-Bryce">Lush Mesa Bryce</a>** adds Bryce pillars.
- **Moorlands:** hilly lowlands of long grass, mud and podzol dotted with lakes, with plenty of wildlife.
- **<a href="Mystic-Forest">Mystic Forest</a>:** a fantasy swamp with purple-hued mystic trees, glowing leaves, purple fog and glowing goo on the floor.
- **<a href="Shattered-Swamp">Shattered Swamp</a>:** a swamp with stone and tuff pillars, moss patches and bamboo.
- **<a href="Taiga-Spikes">Taiga Spikes</a>:** ice spikes with everything a snowy taiga has. **<a href="Shattered-Taiga-Spikes">Shattered Taiga Spikes</a>** has extreme height differences.
- **<a href="Tropical-Island">Tropical Island</a>:** sandy islands in warm oceans with palm trees, moss carpets, melons and coral.
- **<a href="Volcanic-Moss-Tundra">Volcanic Moss Tundra</a>:** an Iceland-inspired landscape of black sand, black sandstone and blackstone rocks, with lava rivers between basalt walls and moss that grows thicker with height.

##### Underground
<img width="100%" alt="Glacial Caves at lava level" src="https://github.com/user-attachments/assets/1db2ae89-0cd4-4393-9578-3dab3a70295e" />

- **Underground glacier** this came before the vanilla ice caves were announced lol, I have since tried to revamp it to add some verity compared too the vanilla ice caves with some new fetures loot and sound effects :).
- **<a href="Deep-Dark-Green">Deep Dark Green</a>:** the deep dark competing with the underground jungle.
- Underground jungles, underground lush mesa, underground mesa and the fungal and fungle jungle.
- The overhauled vanilla Mushroom Island, with many new mushroom types.

##### Biome placement
- Biomes are placed using TerraBlender. The config has biome weights for the primary, secondary, rare and frozen regions.
- Villages can generate in Moorlands, <a href="Grand-Oasis">Grand Oasis</a>, <a href="Deep-Dark-Forest">Deep Dark Forest</a> and the <a href="Taiga-Spikes">Taiga Spikes</a> biomes.

#### Structures
##### Sky City
<img width="100%" alt="Sky City" src="https://github.com/user-attachments/assets/a4748f97-ffcc-4d73-a02e-485e7ecce3f5" />

- A huge floating city above the mountains, built from a jigsaw structure with streets, roundabouts, fountains and buildings. The fountain's water pours through the island, so you can swim up into the city.
- The **Cloud Condenser** is a building with a working <a href="Clouds#dense-cloud">Dense Cloud</a> farm and a lectern with a book that explains how it works.
- The island has a lumpy outline, with an underbelly of hanging clouds, cloud lobes under the streets, fuzzy edges, rain streaks and long low cloud banks.
- Sky trees come in three shapes, some with gilded trunks.
- Chests use tiered common, rare and epic loot tables, including the razor feather line, golden apples, enchanted books and totems.

##### Others
<img width="100%" alt="Snow Drifts and spire" src="https://github.com/user-attachments/assets/2df5ecc2-0ae1-48c7-a9ae-49b9e28d9981" />

- **Windmills** in <a href="The-Netherlands">The Netherlands</a>. They have moving parts when Create is installed.
- **Snow drifts** in Glacier, <a href="Cold-Mesa">Cold Mesa</a> and <a href="Taiga-Spikes">Taiga Spikes</a>, there are a fair few different variations and rare 40-block and 150-block tall spiral snow and ioce spires. The tallest has a reward chest at its summit.
- Jellycoral structures, Bryce pillars, boulders, stick piles, huge mushrooms, palm groves and oasis fossils.

#### Mobs
<img width="100%" alt="Saddled Puckoos" src="https://github.com/user-attachments/assets/10488ce4-9c84-419a-b18c-ef23c84210bd" />

- **Puckoo:** a chicken, koi and duck hybrid that likes eating the moss off pebbles. Tame it with a <a href="Other-Items#mossy-pebble">Mossy Pebble</a> or by riding it. It can be saddled, and spawns on beaches.
- **Giant Tortoise** Inspired by the giant tortoises from terraria, a hostile mob that drops scutes.
- **Jellyfish:** found in <a href="Jellyfish-Fields">Jellyfish Fields</a>, and washes up on beaches and milked for jellyfish jam.
- **Piranha:** comes in small, normal and large sizes. they are lured away with bait, they spawn in jungle and swamp water, a single one does little damage, but they can spawn in large groups which is where they get scary and there is a config option to make them less aggressive.
- **Treefrog** spawns in swamps jungles and drops frogs legs which can bee food or turned into a frog helmet.
- **Hoppleshroom:** found in mushroom biomes.
- **Harpy** a flying mob also inspired by terraria, they throw razor feathers at players which they drop on death. 
- **Worm:** spawns more often in rain and always in thunderstorms. Place a worm with a right-click, pick it up with shift-right-click, and breed two in a composter with compost.

#### Blocks and Items
<img width="100%" alt="All of the blocks added by the mod" src="https://github.com/user-attachments/assets/b664a534-c310-4971-bcfc-e02434d9d464" />

- **Wood sets:** Mystic, Sky, Gilded Sky and Palm, each with a full set of blocks, stripped logs, doors, signs, hanging signs and boats.
- **<a href="Clouds#dense-cloud">Dense Cloud</a>:** a translucent cloud block with brick, slab and stair variants. It gives a floaty slow fall, and can be farmed (see below).
- **Nether ores:** coal, copper, emerald, iron, lapis and redstone, found in The underground Netherlands.
- **<a href="Other-Blocks#grass-stone">Grass Stone</a>:** forms the sea floor of <a href="Jellyfish-Fields">Jellyfish Fields</a> can be crafted with grass and stone.
- **Pebbles and <a href="Other-Items#mossy-pebble">Mossy Pebbles</a>:** hold right-click and release to throw, like a bow, can be placed on the ground with a shift click and then stacked, and also mossy pebbles are used to breed puckoos.
- <a href="Other-Blocks#stick-pile">Stick Piles</a>, <a href="Black-Sandstone#sand-and-full-blocks">Black Sand</a> and <a href="Black-Sandstone#sand-and-full-blocks">Black Sandstone</a>, huge colored mushrooms, Goo, and Bait for luring piranhas.
- **Gear and food:** <a href="Tools-and-Armour#frog-helmet">Frog Helmet</a>, <a href="Tools-and-Armour#jellyfishing-net">Jellyfishing Net</a>, <a href="Tools-and-Armour#razor-feather">Razor Feathers</a> (diamond and netherite) and <a href="Food#cooked-piranha">Cooked Piranha</a>.

##### Dense Cloud farming
<img width="100%" alt="Dense Cloud Farm" src="https://github.com/user-attachments/assets/e274c269-ffec-41e7-9d5f-d41a5e558e93" />

Build a column with magma at the bottom, water on top of it, and a blue ice block above the water. <a href="Clouds#dense-cloud">Dense Cloud</a> then buds outward from any <a href="Clouds#dense-cloud">Dense Cloud</a> next to the ice, in a flattened cloud shape.
- The blue ice must be at Y 200 or higher, and at most 20 blocks above the water.
- Cloud grows out to 10 blocks sideways and 5 blocks up or down from the ice.
- It only buds from full <a href="Clouds#dense-cloud">Dense Cloud</a> blocks, so place one next to the ice to start the farm. It never grows into a space a player or mob is standing in.
- It breaks almost instantly and is easily blown up, so it can be harvested by hand or by machine.

#### Recipes and Advancements
- Recipes for Pebbles, <a href="Other-Blocks#stick-pile">Stick Piles</a>, <a href="Tools-and-Armour#razor-feather">Razor Feathers</a>, <a href="Food#cooked-piranha">Cooked Piranha</a>, <a href="Black-Sandstone#sand-and-full-blocks">Black Sand</a>, <a href="Other-Blocks#grass-stone">Grass Stone</a>, the <a href="Tools-and-Armour#frog-helmet">Frog Helmet</a>, the <a href="Tools-and-Armour#jellyfishing-net">Jellyfishing Net</a> and the <a href="Clouds#dense-cloud">Dense Cloud</a> variants.
- An advancement tree: taming a Puckoo, obtaining a Worm, collecting a Bucket of Goo, crafting <a href="Mystic-Wood-Set#building-blocks">Mystic Planks</a>, obtaining a <a href="Tools-and-Armour#frog-helmet">Frog Helmet</a>, eating <a href="Food#cooked-piranha">Cooked Piranha</a>, luring a piranha with bait, visiting <a href="The-Netherlands">The Netherlands</a> and mining its diamond ore, and a challenge for visiting every biome the mod adds.

#### Visuals and sound
- LabPBR normal and specular maps are included for shader packs. Heightmaps and a few blocks still need tweaking.
- The Glacier has an ambient ice cracking and groaning sound (sources in credits.md).

#### Compatibility
- **Create:** <a href="The-Netherlands">The Netherlands</a>' windmill generates as a working Create variant.
- Tested against a grid of popular worldgen mods, and our features avoid vanilla's shared feature lists so they don't cause feature order cycle crashes. If you do find one, please open a GitHub issue with the mod and versions.
- Spawns are driven by biome tags, so third-party swamp, mushroom and similar biomes pick up our mobs automatically.

#### Licence
ExtraBiomes is licensed under GPL-3.0.

Worlds made on any 3.10.0 beta are compatible with this release. There may still be some bugs so please report any on the issue tracker :)

## 3.10.0-beta-12

### ExtraBiomes for Java Edition v3.10.0 Beta 12
A small beta update this time with a couple of bug fixes :)
### Changes

#### Fixes
##### Trees
<img width="100%" alt="Palm tree" src="https://github.com/user-attachments/assets/648b09bd-18e3-4b04-8c6f-c14ff2067af9" />

- Adjusted Palm tree's leaf placement too allow leaf decay too happen properly, the tree's now have a cross of logs at the top, and no leaves remain floating.
- Fixed a bug with saplings not growing on 26.3 (and added a regression test to catch this in the future)
##### Mobs 
<img width="100%" alt="Jellyfish"  src="https://github.com/user-attachments/assets/e95fa1db-a385-4aa9-8685-3cbee10705ab" />

- Allowed jellyfish to breath underwater again... when I let them wash up on beaches and breath on the land, It would Appear I made it so they couldn't breath underwater, and they would drown lol

#### Regression Tests
- Added a new gametest to catch the tree bug and jellyfish bug again in the future :)

## 3.10.0-beta-11

### ExtraBiomes for Java Edition v3.10.0 Beta 11
<a href="Clouds#dense-cloud">Dense Cloud</a> is now farmable, and the Sky City has a new building that shows you how, alongside a round of fixes from playtesting beta 10.
### Changes

#### World Generation
##### Biome placement 
- The map below shows the same seed on extrabiomes v3.10.0- beta 10 and 11, extrabiome's biomes have been highlighted.
<img width="100%" alt="before_after" src="https://github.com/user-attachments/assets/110ed8bb-faa2-45a5-bd66-3eae1615d476" />

- several biomes generate to be closer to the Bedrock version:
  - Moorlands are far more common: they now generate in temperate and dry lowlands from cool to warm climates, and moved to a full-weight region.
  - <a href="The-Netherlands">The Netherlands</a> is about seven times more common: it and <a href="The-Netherlands-Mutated">The Netherlands Mutated</a> swapped terrain bands, so the tulip version now takes the larger share.
  - <a href="Jungle-Marsh">Jungle Marsh</a> is wider. <a href="Fungle-Jungle">Fungle Jungle</a> and <a href="Taiga-Spikes">Taiga Spikes</a> cover more terrain, and <a href="Jellyfish-Fields">Jellyfish Fields</a> now also appear in warm oceans.
  - Glaciers and <a href="Volcanic-Moss-Tundra">Volcanic Moss Tundras</a> are now vast, spread-out biomes: each one is much bigger, but they turn up less often.
  - <a href="Floating-Jungle">Floating Jungle</a> and <a href="Charred-Forest">Charred Forest</a> were almost impossible to find. Both now have much wider ranges.
  - <a href="Mystic-Forest">Mystic Forest</a> is less common, and <a href="Deep-Dark-Green">Deep Dark Green</a> is rarer underground.
  - The default biome weights are doubled (primary 40, secondary 40, rare 20), so ExtraBiomes biomes cover a larger share of the world. Glacier and <a href="Volcanic-Moss-Tundra">Volcanic Moss Tundra</a> have their own new "Frozen Biome Weight" option (default 20). Existing config files keep their old values until edited or deleted.

##### Sky City
<img width="100%" alt="Cloud Condenser" src="https://github.com/user-attachments/assets/92845848-ad37-4cf1-a0c6-96de3db49604" />


- New building: the Cloud Condenser. It has a magma-heated water tank with blue ice hung above it on a tall wooden frame, a puff of <a href="Clouds#dense-cloud">Dense Cloud</a> already growing around the ice, and a lectern at the entrance with a book that walks through how the farm works. It sits on a trimmed brick plaza with benches, flowers and lantern posts. It generates along the Sky City paths like the other buildings.


#### Blocks
##### Dense Cloud farming
<img width="100%" alt="Dense Cloud Farm" src="https://github.com/user-attachments/assets/e274c269-ffec-41e7-9d5f-d41a5e558e93" />



<a href="Clouds#dense-cloud">Dense Cloud</a> can now be grown instead of only being mined from Sky Cities. Build a column with magma at the bottom, water on top of it, and a blue ice block above the water. <a href="Clouds#dense-cloud">Dense Cloud</a> then buds outward from any <a href="Clouds#dense-cloud">Dense Cloud</a> next to the ice, in a flattened cloud shape around it.

- The blue ice must be at Y 200 or higher, around where Sky Cities generate, and at most 20 blocks above the water. The water has to sit directly on a magma block.
- Cloud grows out to 10 blocks sideways and 5 blocks up or down from the ice.
- Cloud only buds from existing <a href="Clouds#dense-cloud">Dense Cloud</a>, so place a block of it next to the ice to start the farm. Only full <a href="Clouds#dense-cloud">Dense Cloud</a> blocks bud, not the slabs, stairs or bricks.
- Cloud never grows into a space a player or mob is standing in.
- It breaks almost instantly or have a low blast resistance so can easily be exploded, so it can be harvested by hand or with a machine.


#### Fixes
- <a href="Palm-Wood-Set#tree-logs-and-wood">Palm leaves</a>, along with the Mystic and <a href="Sky-Wood-Set#tree-logs-and-wood">Sky leaves</a>, are now mined quickly with a hoe and with shears. They were missing from the leaves tag, so no tool was effective on them.
- Palm logs and palm wood can now be stripped with an axe.
- Fixed axes not stripping any of the Mystic, Sky, Gilded Sky or Palm logs and wood on the newest NeoForge versions.
- <a href="Palm-Wood-Set#tree-logs-and-wood">Stripped Palm Wood</a> is now counted as a log, and the palm and gilded sky logs now appear in the log item tags, so they work with recipes and tools that look for logs.
- Added the missing block and item tags for our blocks, so recipes and other mods that ask for a whole group now accept ours. The Mystic, Sky, Palm and Gilded Sky doors, trapdoors, buttons, pressure plates, stairs, slabs, signs and hanging signs are now in the matching wooden tags. Saplings are now in the sapling tag, <a href="Black-Sandstone#sand-and-full-blocks">Black Sand</a> in the sand tag, <a href="Clouds#dense-cloud">Dense Cloud</a> and <a href="Black-Sandstone#sand-and-full-blocks">Black Sandstone</a> stairs and slabs in the stairs and slabs tags, and the stripped logs and woods and the nether ores in the common `c:` tags. A test now checks that every wood type, sapling and nether ore is tagged on every loader.
- Pebbles no longer destroy other blocks. Placing one used to wipe out redstone, levers and other small blocks on the ground, and pebbles generating in the world could replace tree trunks. They now only take the place of air, or of lava and water, and a pebble placed in water is waterlogged.
- Jellyfish on beaches now only spawn between Y 62 and 64 and within 5 blocks of water, instead of anywhere on the sand.
- Fixed signs and hanging signs from every wood type rendering with no board on the newest versions, leaving just floating text. They now show the proper sign, with matching textures for each wood.

## 3.10.0-beta-10

### ExtraBiomes for Java Edition v3.10.0 Beta 10
A small one this time just addressing a few bug fixes and oversites
### Changes

#### Mobs
##### Worms
- Two worms placed inside a composter that has compost in it will breed. Each breeding uses one level of compost, and the new worm drops out of the bottom of the composter.
- Worm items can be placed straight into a composter by right-clicking its top.
- Added a new Easter egg.
An example worm farm using this setup can be shown here:
<img width="100%" alt="Worm farm" src="https://github.com/user-attachments/assets/85f679bc-4291-4e40-ae0d-84da57de3a6a" />


#### World Generation
##### Moorlands
<img width="100%" alt="moorlands" src="https://github.com/user-attachments/assets/8acad46a-8ef7-4df2-abeb-6f52024a6d20" />

- Almost every block of the Moorlands floor is now tall grass, with the dry grass still mixed in.
- Moorlands mud patches are now about 20 blocks across like Bedrock, instead of small speckles, and podzol now forms big smooth blobs like Bedrock, wider in some regions and smaller in others, instead of scattered single blocks.
##### The Netherlands
<img width="100%" alt="the netherlands" src="https://github.com/user-attachments/assets/af2d570b-8fc2-4f17-ad34-2fd0a1dc5e7e" />

- <a href="The-Netherlands">The Netherlands</a> tulips are planted in neat colour stripes like Bedrock, instead of being scattered at random.
#### Items
##### Pebbles
- Throwing a pebble now has a 0.8 second charge-up: hold right-click and release, like a bow. Releasing early does nothing and keeps the pebble. This replaces the old half-second throw cooldown.
- Sneak-clicking the air no longer uses up a pebble without throwing it, and you can now throw pebbles while aiming at a block.

#### Fixes
<img width="100%" alt="20261004_013142" src="https://github.com/user-attachments/assets/d3edba15-43e2-42c7-beb4-995df3dbd6da" />
<img width="100%" alt="20261004_013125" src="https://github.com/user-attachments/assets/ea6c21ca-36ee-4a53-85d1-6907151d3e59" />

- The <a href="Tools-and-Armour#frog-helmet">Frog Helmet</a> and the <a href="Tools-and-Armour#jellyfishing-net">Jellyfishing Net</a> can now be crafted, using the same recipes as Bedrock.
- Palm trees, and the log-supported leaves of the <a href="Floating-Jungle">Floating Jungle</a> giant trees, now decay when their logs are removed. Their leaves were being generated as permanent.
- Huge mushroom blocks now render like vanilla ones: faces that used to touch another mushroom block show the pore texture once the neighbour is gone, instead of the cap texture.
- Jellyfish now actually spawn in <a href="Jellyfish-Fields">Jellyfish Fields</a>. They shared a spawn cap of 5 with squid and dolphins; they now use the same, much larger, cap as piranhas. They stay rare on beaches, where only about one in fifty spawn attempts succeeds.
- The mod menu entry has its icon and links to the project page and issue tracker.
- Fixed a rare world generation crash ("Requested chunk unavailable during world generation") caused by Glacier water pools and ponds placed in the last columns of a chunk.
- Removed the "missing BiomeFilter" errors from the log for the Moorlands, Netherlands, Glacier and <a href="Volcanic-Moss-Tundra">Volcanic Moss Tundra</a> features.

## 3.10.0-beta-9

### ExtraBiomes for Java Edition v3.10.0 Beta 9
### Changes
#### World Generation
- Moorlands now grow short and tall dry grass instead of dead bushes, with denser double tall grass on versions that support it.
- <a href="Deep-Dark-Forest">Deep Dark Forest</a> and other biomes' fog distances now match Bedrock on the versions that support it, and the deepdark forest is now limited too the surface and ~30 blocks above to stop the caves below being full of sculk.
- Fixed a crash caused by feature ordering conflicts multiple other popular world gen mods across different versions as Identified by https://github.com/finleyaubin/ExtraBiomes/tree/compat-grid.
##### Floating Jungle
The <a href="Floating-Jungle">Floating Jungle</a> Has had a massive overhaul!
<img width="100%" alt="Floating Jungle" src="https://github.com/user-attachments/assets/f7444b19-aa3d-4de9-b55b-48d787fe475e" />

- Sky islands now hang 28 to 60 blocks above the mountain peaks: grass and moss tops over stone cones, with jungle trees, vines and roots trailing from their undersides and flat-bottomed wisps of dense cloud drifting below. Some have a waterfall spilling off the rim.
- Archipelagos join a large island to smaller ones with giant log canopy bridges, and the rarest has an overgrown ruin around a chest of loot.
- A rare island carries a vanilla jungle temple.
- Colossal jungle trees rise from the peaks, about ten times the height of a normal jungle tree at 100 to 130 blocks. Each has a trunk around 20 blocks thick, buttress roots, sweeping branches, a layered crown, moss, azalea leaves and hanging vines. They are very rare, and do not generate where the peak leaves no room below the build limit.
##### Glacier
Glacier gets a full overhaul, above and below the ice.
<img width="100%" alt="Glacial Caves at lava level" src="https://github.com/user-attachments/assets/1db2ae89-0cd4-4393-9578-3dab3a70295e" />

###### Underground
<img width="100%" alt="Meltwater Waterfall" src="https://github.com/user-attachments/assets/7f8355f3-beba-4f78-9150-6da530f54578" />

- Glacier caves are now geothermal. Every pool of lava is lined in basalt, and lava drips from cave ceilings in lavafalls wrapped in a wide shell of basalt that keeps nearby ice from melting into cobblestone.
- Magma veins glow through the ice, and the ice turns to deep blue ice further down.
- Chunky snow pillars rise from cave floors and basalt pillars hang from the ceilings.
- Small meltwater pools sit in the caves, and cave water freezes over into underground ice lakes.
- Chests are sealed inside blocks of regular ice. They use the igloo loot table plus one or two pottery sherds.
- Snow golems now spawn deep underground in the Glacier, at least 8 blocks below the surface, with no more than three near any one player.
- Ice cracks and groans in the Glacier as an ambient sound (sources in credits.md).

###### Surface
<img width="100%" alt="Glacial Surface with geyser in the corner" src="https://github.com/user-attachments/assets/1986539a-8b58-496c-b756-6c219d265fae" />

- Crevasses cut into the ice, with snow bridges across some of them.
- Meltwater streams run downhill across the glacier. Most end in a plunge pool, and around half of those have a geysers using the new potent sulfur (only on 1.26.2 and up).
- Some streams sink into a wide shaft that bores down through the ice. Where it meets hard rock it turns and follows the rock sideways, dropping again where it can, and it ends in a large open chamber. Shafts and tunnels are 5 to 11 blocks wide and chambers up to about 19.
- Glacial ponds, gravel moraine and andesite boulders dot the surface.
- Glacier water is now a pristine, clearer pale blue. The biome is slightly warmer, so surface water no longer freezes. I side effect of this is that It rains instead of snows, ice and snow blocks do not melt at this temperature.



##### Sky City
The clouds under the Sky City are redone so they look a bit more natural instead of grid like The city on top is unchanged. 
<img width="100%" alt="Sky city from below" src="https://github.com/user-attachments/assets/2e125206-e1d3-4f3c-93d6-d423428bd9dd" />

- The island the city sits on has a lumpy, irregular outline and an underbelly of hanging cloud pouches instead of a smooth stepped cone.
- Clouds under each street and building now hang as rounded lobes, and the gaps between paths are filled with organic oval slabs in several sizes instead of identical squares.
- Larger clouds sit off to one side of the city instead of stacking up directly underneath it, with smaller cloudlets trailing off below and beside them so the clouds thin out gradually.
- Sky trees now grow on some of the flat cloud in the gaps between paths and on the smaller flat-topped cloudlets.
- The new <a href="Clouds#dense-cloud">Dense Cloud</a> slabs and stairs round off the curves of the clouds, so their undersides and edges are smoother.
- Cloud edges are fuzzier and some clouds hang thin threads of cloud from their undersides. A few clouds trail rain streaks, and long low cloud banks stretch out far from the city, some with trees of their own.
- Sky trees come in three shapes now (the original, a tall spruce-like one and a broad round one), some with a gilded trunk, with saplings at their feet.
- The fountain's water still pours through the island and falls to the ground, so you can swim up into the city.

#### Blocks
<img width="100%" alt="New translucent dense clouds" src="https://github.com/user-attachments/assets/07565cd1-c8c7-4d0c-b680-15883b413329" />

- <a href="Clouds#dense-cloud">Dense Cloud</a> and <a href="Clouds#dense-cloud-bricks">Dense Cloud Brick</a> (and the brick slab and stairs) are now slightly translucent.
- Added <a href="Clouds#dense-cloud">Dense Cloud Slab</a> and <a href="Clouds#dense-cloud">Dense Cloud Stairs</a>, crafted from <a href="Clouds#dense-cloud">Dense Cloud</a> like the brick versions. They break as easily as <a href="Clouds#dense-cloud">Dense Cloud</a> and give the same floaty slow fall effect when you drop onto them.
  


#### Mobs
- Puckoos can now have saddles equipped again on newer versions.
  <img width="100%" alt="Saddled Puckoos" src="https://github.com/user-attachments/assets/10488ce4-9c84-419a-b18c-ef23c84210bd" />


#### Misc
- The licence has been updated from MIT to GPL-3.0.
##### Minecraft versions
- Added support for Minecraft 1.21.8, 1.21.10, 1.21.11, 26.1.2, 26.2 and 26.3 meaning that the mod now supports all versions from 1.20.1 (The latest version when I started development) all the way up too the current game release :D
#### Beta status
Still a beta release - the Java port remains newer and less battle-tested than the Bedrock addon, so please keep reporting anything that looks wrong on the GitHub issue tracker, however I think that extrabiomes is nearing the first full Java release.

## 3.10.0-beta-8

### ExtraBiomes for Java Edition v3.10.0 Beta 8
### Changes

#### World Generation
<img width="100%" alt="Snow Drifts and spire" src="https://github.com/user-attachments/assets/2df5ecc2-0ae1-48c7-a9ae-49b9e28d9981" />

- Added 10 new snow drifts to Glacier, <a href="Cold-Mesa">Cold Mesa</a> and <a href="Taiga-Spikes">Taiga Spikes</a> biomes: a cornice ridge, a sastrugi field, a crescent dune, a moraine drift with boulders, a giant swirl, a twisting spire, a breaking wave, a spiral cone, and rare 40-block and 150-block tall spires.
- Snow drifts now include powder snow, blue ice, and glacial gravel, andesite and calcite deposits.
- The 150-block spire has a reward chest at its summit.
- <a href="The-Netherlands">The Netherlands</a> and its wheat-field variant are now netherrack all the way down to bedrock, with caves and ravines carving through it.
- <a href="The-Netherlands">The Netherlands</a> underground now has patches of basalt and blackstone, plus basalt pillars hanging from cave ceilings.
- Fixed grass generating on cave floors in <a href="The-Netherlands">The Netherlands</a>, and dirt on its ocean floors (now netherrack, matching Bedrock).
- Netherlands ores now generate all the way down to bedrock instead of stopping around y=0.
- Fixed grass generating on cave floors under <a href="Jellyfish-Fields">Jellyfish Fields</a>.

#### Items
<img width="100%" alt="New Spawn Eggs" src="https://github.com/user-attachments/assets/4fdd19cd-5ef6-4c2e-8634-d5ee4591d886" />

- Created updated spawn egg textures for all too match the new vanilla spawn egg styles in all versions above 1.21.5

#### Blocks
<img width="100%" alt="2026-09-25_23 18 23" src="https://github.com/user-attachments/assets/06187c41-fe6f-445b-9d72-ba881425b33a" />

- Added Nether Coal, Copper, Emerald, Iron, Lapis and Redstone Ores (ported from Bedrock), which replace the vanilla stone ores in <a href="The-Netherlands">The Netherlands</a>.
- Added <a href="Other-Blocks#grass-stone">Grass Stone</a> (ported from Bedrock, including its rare Easter egg top texture). It now forms the sea floor of <a href="Jellyfish-Fields">Jellyfish Fields</a> wherever there is no moss. Craftable with short grass over stone.
- Custom wood signs (Mystic, Sky, Palm, Gilded Sky): fixed break particles showing the missing-texture sprite instead of the sign's plank texture.

#### Visuals
<img width="100%" alt="2026-09-25_22 46 09" src="https://github.com/user-attachments/assets/99719abc-5745-4c92-8e64-c1f9b3ed1af9" />

- Generated LabPBR normal/specular maps from ported from the Bedrock addon's PBR set, however heightmaps and a few blocks need some tweaking still.
- Updated the palm sapling model (again and again still having issues with it lmaooo).



#### Misc
- Fixed NeoForge jars shipping without their `data/neoforge/**` generated tags. (only used in by dense cloud blocks so not a big deal)
- Reorganized the block and item textures into sub folders (mushrooms, black sand, clouds, nether ores, grass stone, one folder per wood set, spawn eggs, boats, food, tools, doors and signs).

#### Beta status
Still a beta release - the Java port remains newer and less battle-tested than the Bedrock addon, so please keep reporting anything that looks wrong on the GitHub issue tracker.

## 3.10.0-beta-7

### ExtraBiomes for Java Edition v3.10.0 Beta 7
### Changes

#### Structures
##### Sky City
<img width="100%" alt="Sky City" src="https://github.com/user-attachments/assets/a4748f97-ffcc-4d73-a02e-485e7ecce3f5" />

- size matched to the Bedrock addon's actual scale (jigsaw depth 7 → 20, the vanilla max) - it's now noticeably larger and denser.
- fixed several trapdoors and stairs left in the wrong spot by the Bedrock port, across all four buildings and most of the path pieces.
- added a new, much rarer path piece - a roundabout with a statue centerpiece.
##### Jungle Pillars 
<img width="100%" alt="Jungal Pillars" src="https://github.com/user-attachments/assets/2cc2b2f7-82bb-46de-b193-0e9303086b26" />

- <a href="Jungle-Pillars">Jungle Pillars</a>: added a bDubs-inspired weathering pass - noise-clustered stone variants (deepslate/tuff at the base, shading up through mossy/cracked stone to clean andesite/diorite near the crest), plus vines and grass/moss patches (with the occasional sapling, bamboo, azalea, or fern) grown live on whichever faces of the placed structure actually turned out exposed. The raw pillar shapes themselves are untouched.

#### Loot
- Sky City chests: reworked the common/rare/epic loot tables so a full chest can't roll all nuggets - junk and gear now come from separate pools, and rare/epic chests can pull the razor feather line's diamond/netherite tiers, golden apples, enchanted books, and totems instead of just golden armor.

#### Biomes
<img width="100%" alt="Grand Oasis Vilage" src="https://github.com/user-attachments/assets/9bf2bb59-7621-40c6-a0dc-29029bf7e4fa" />


- Villages: vanilla village structure sets can now spawn in ExtraBiomes biomes with matching terrain - Moorlands (plains), <a href="Deep-Dark-Forest">Deep Dark Forest</a>/<a href="Taiga-Spikes">Taiga Spikes</a>/<a href="Shattered-Taiga-Spikes">Shattered Taiga Spikes</a> (taiga), <a href="Grand-Oasis">Grand Oasis</a> (savanna).
- Mushrooms: fixed several bugs preventing small mushrooms from spawning underground and on mycelium floors (a standalone underground scatter had no placement modifiers at all, and the floor-conversion feature couldn't act on grass or on already-mycelium ground). The mod's 9 existing colored small mushroom blocks are now actually used in world generation instead of always falling back to vanilla red/brown. Vanilla <a href="https://minecraft.wiki/w/Mushroom_Fields">Mushroom Fields</a> (and any other mushroom-tagged biome, modded included) now gets the same small mushroom variety as <a href="Fungle-Jungle">Fungle Jungle</a>.

#### Mobs
- Puckoo: doubled beach spawn weight - noticeably more common along the shore.
- Jellyfish: beach spawns now wash up on the sand instead of appearing in the water, and no longer take drowning damage while stranded there.
- Worm: shift-right-clicking a worm now picks it up as an item, matching the Bedrock addon. A renamed worm keeps its name across the item/entity round-trip.

#### Compatibility
- Boulders/stick piles: no longer added to every third-party mod's forest/jungle/plains biome via the broad vanilla tags - a large enough modpack could hit a "Feature order cycle found" world-load crash once another mod's biome happened to share one of these features (seen with Ars Elemental and Biomes We've Gone). Now added only to vanilla's and this mod's own biomes via a curated list.
- <a href="Mystic-Forest">Mystic Forest</a>: no longer shares its flowers, grass, or mushroom patches with vanilla's versions of those features, for the same cross-mod crash reason above.
- Fixed a crash placing structures (huge mushrooms, <a href="Jungle-Pillars">Jungle Pillars</a>, glacier snow drifts, etc.) whenever Ars Nouveau was installed alongside this mod.

#### Beta status
Still a beta release - the Java port remains newer and less battle-tested than the Bedrock addon, so please keep reporting anything that looks wrong on the GitHub issue tracker.

## 3.10.0-beta-6

### ExtraBiomes for Java Edition v3.10.0 Beta 6
### Changes
#### Boats

<img width="100%" alt="2026-09-07_23 27 46" src="https://github.com/user-attachments/assets/6d8ada43-6cb1-4c52-86c6-676fe73b51a5" />

- added boats, with new textures created by my brother Alex for the gilded sky boat
#### Biomes
- <a href="Mystic-Forest">Mystic Forest</a>: added the swamp-tagged vegetation, huge mushrooms, forest flowers, and tall grass that Bedrock's biome tags implied but the Java port was missing.
- <a href="The-Netherlands-Mutated">The Netherlands Mutated</a>: fixed farmland tilling onto ocean floors below sea level - it's now restricted to dry land.
- <a href="Jellyfish-Fields">Jellyfish Fields</a>: jellycoral no longer carpets the entire sea floor - scatter density greatly reduced.
- <a href="Grand-Oasis">Grand Oasis</a>: thinned out overcrowded palm trees, made surface fossils more common, and added a light dead bush scatter.
- <a href="Volcanic-Moss-Tundra">Volcanic Moss Tundra</a>: the lava river now renders as a continuous, wider channel instead of scattered specks; basalt pillars no longer overlap into lava/magma; the high-elevation moss floor no longer carves through magma banks; moss density now ramps smoothly with elevation instead of cutting off abruptly at a fixed height.

#### Compatibility
- Fixed Create-compat windmill structures: kinetic blocks (belts, etc.) downstream of the Windmill Bearing were frozen in place after worldgen and never started spinning.

#### Beta status
Still a beta release - the Java port remains newer and less battle-tested than the Bedrock addon, so please keep reporting anything that looks wrong on the GitHub issue tracker.

## 3.10.0-beta-5

### ExtraBiomes for Java Edition v3.10.0 Beta 5
### Changes

#### Biomes
- Fixed several Sky City structures having wrong or missing block states from the NBT porting tools - affected stair, fence gate, button, door, and trapdoor rotations, glass panes/fences not connecting, and a stripped <a href="Sky-Wood-Set#tree-logs-and-wood">Sky Log</a> id typo that dropped it from structures entirely.
- Fixed several Sky City buildings and the windmill structure missing their chest loot tables.

#### Items & Blocks
- Fixed <a href="Palm-Wood-Set#tree-logs-and-wood">Palm Sapling</a>'s frond position being wrong (it looked disconnected from the trunk), and its leaf/frond faces not rendering when viewed from behind.
- Fixed Pebble and <a href="Other-Items#mossy-pebble">Mossy Pebble</a> blocks dropping nothing when broken.

#### Beta status
Still a beta release - the Java port remains newer and less battle-tested than the Bedrock addon, so please keep reporting anything that looks wrong on the GitHub issue tracker.

## 3.10.0-beta-4

### ExtraBiomes for Java Edition v3.10.0 Beta 4
### Changes

#### Biomes
<img width="100%" alt="2026-08-28_13 21 16" src="https://github.com/user-attachments/assets/19b20f5b-b189-424e-9dc2-2a771a34220c" />

- Reworked Bryce Pillars generation for sturdier, better-shaped spires.
- <a href="Jungle-Pillars">Jungle Pillars</a>' stone spires are now sunk into the ground instead of sitting on top of it.
- <a href="The-Netherlands">The Netherlands</a>' wheat fields and hydration are now painted deterministically across the whole floor of each chunk column instead of scattering probabilistically, fixing wheat and buried ponds that were sparse or often failed to place at all; vanilla springs and default grass/flowers no longer pollute the farmland biomes' floor.
- Dropped the Netherlands canal feature.
- Enlarged Sky City to match its Bedrock counterpart's size (its jigsaw recursion depth was capped well below Bedrock's).
- Fixed Sky City's fountains never actually holding water - their water column relied on a Bedrock-only mechanic that does nothing on Java, so the water just sat inert.
- Rebalanced Sky City's structure piece pool to favor multi-exit pieces (cross, roundabout, fountain) over corridors/dead-ends, so each generated instance branches wider and has more total footprint.
- Fixed <a href="Charred-Forest">Charred Forest</a> using a partial depth range instead of the full range every other rare-overworld-region biome uses.
- Jellycoral structures now check that enough of their placement footprint is actually underwater before generating, since their templates no longer bundle their own water fill.

#### Mobs
<img width="100%" alt="2026-08-28_12 42 55" src="https://github.com/user-attachments/assets/9560c1e3-7e48-4ee3-b944-8c414ae2198f" />
- Piranhas no longer attack players' tamed animals.
- Piranha bait can now be picked up and re-thrown again after landing, and their remaining health carries over as durability instead of resetting.
- Added a config option to make piranhas more tame (less aggressive).
- Added an advancement for luring a piranha away with bait.
- Piranha spawns now have their own local density cap, independent of the shared water-ambient category cap.
- Harpies now use a fixed minimum spawn height instead of an offset from the world's top.
- Worms now spawn based on current weather (rare in clear weather, common in rain, guaranteed in thunder) instead of at a flat rate year-round.
- Puckoos can now spawn naturally on beach biomes, instead of only being obtainable via eggs or breeding.
- Piranha, Treefrog, Hoppleshroom, and Jellyfish spawn biomes are now driven by biome tags instead of hardcoded lists, so third-party swamp/mushroom biomes tagged into either mod-loader's convention tags pick up these spawns automatically - and this mod's own biomes now contribute back into those same tags.
- <a href="Tools-and-Armour#frog-helmet">Frog Helmet</a> now has proper durability instead of being unbreakable.

#### Compatibility
<img width="100%" alt="2026-08-28_13 19 38" src="https://github.com/user-attachments/assets/20f1a5fb-2511-4305-b7dc-e4613c04aab5" />

- Added a Create mod compatibility windmill: when Create is installed, <a href="The-Netherlands">The Netherlands</a>' windmill generates as a functional Create-powered variant instead of the plain decorative structure.

#### Items & Blocks
- Improved Mystic tree generation.

#### Beta status
Still a beta release - the Java port remains newer and less battle-tested than the Bedrock addon, so please keep reporting anything that looks wrong on the GitHub issue tracker.

## 3.10.0-beta-3

### ExtraBiomes for Java Edition 3.1.0 Beta 3
### Changes

#### Biomes
- Fixed <a href="Floating-Jungle">Floating Jungle</a> spawning over flat terrain instead of mountain peaks - its erosion band never actually matched vanilla's real Peaks/Slopes range.
- Fixed a game-crashing "Feature order cycle" that could occur between vanilla <a href="https://minecraft.wiki/w/Dark_Forest">Dark Forest</a> and <a href="Jungle-Marsh">Jungle Marsh</a> once both shared stick pile generation; <a href="https://minecraft.wiki/w/Dark_Forest">Dark Forest</a> no longer generates stick piles (every other forest biome still does).
- Rebalanced huge mushroom colors against vanilla's red/brown so modded colors actually show up in <a href="https://minecraft.wiki/w/Mushroom_Fields">Mushroom Fields</a>/<a href="https://minecraft.wiki/w/Dark_Forest">Dark Forest</a> instead of reading as barely-there.
- Split the primary TerraBlender region in two and rebalanced region weights, spreading this mod's ~17 biomes across two regions instead of one to fix biome-adjacency generation quirks and rare-biome weighting.
- Fixed the mesa "regular vanilla ore" fix from the last release never actually taking effect - it was written to the wrong (1.21+-style) tag path for this version of Minecraft.
- Made <a href="Clouds#dense-cloud">Dense Cloud</a> (and its brick/slab/stairs variants) properly translucent to light instead of fully opaque.
- Stick piles no longer intersect trees/terrain they land inside of, or float over ledges and gaps - placement now checks the whole footprint's floor, not just one sampled point.
- Raised stick pile placement by one block so it no longer sits sunk into the ground.
- Fixed the stick pile item icon rendering with no inventory/GUI framing, and made it mineable with an axe.
- <a href="Grand-Oasis">Grand Oasis</a>'s palm groves and Oasis puddle placement no longer float above or bury under uneven sand.
- Oasis surface fossils are now more common (1-in-10 instead of 1-in-48).
- The windmill structure no longer floats over uneven terrain.
- <a href="Jungle-Pillars">Jungle Pillars</a> now caps its stone spires with grass so jungle trees and vegetation can actually grow on top of them, not just on the ground between them.
- <a href="Floating-Jungle">Floating Jungle</a> now generates jungle trees, which were missing entirely.

#### Mobs
- Fixed piranhas not actually swimming to chase bait - their move-toward call was never picked up by their smooth-swimming AI, so they'd just stare at it instead of closing the distance.
- Piranhas now vary in size (small/normal/large, weighted like Bedrock's spawn table), scaling health, attack damage, and their model/hitbox together instead of every piranha being identical.
- Puckoos can now actually be tamed by feeding them a <a href="Other-Items#mossy-pebble">Mossy Pebble</a> (their real Bedrock taming method) alongside the existing ride-and-buck path.
- Puckoos now have proper ambient, hurt, and death sounds instead of borrowing a chicken's.
- Added a saddle render layer so ridden Puckoos actually show their saddle.
- Fixed several other small AI/model issues found during play testing (tortoise charge, hoppleshroom/treefrog hopping, tortoise shell roll pivot).

#### Items & Blocks
- Fixed several wood blocks across the Mystic, Sky, and Palm sets being misnamed "striped" instead of "stripped".
- Gilded Sky wood was missing its Stripped Log and Stripped Wood blocks entirely - added, including their crafting recipes and creative tab entries.
- Fixed block sounds to match the Bedrock reference: leaves no longer use a crystal-chime sound, huge mushroom blocks have a proper sound instead of falling back to wood, and Goo now has a slime squish sound instead of none at all.
- Pebble and <a href="Other-Items#mossy-pebble">Mossy Pebble</a> now have a short throw cooldown so they can't be spammed.
- Bait now has proper gravity when thrown instead of barely falling, and floats up to rest at the water's surface instead of sinking to the bottom - keeping it reachable by piranhas.
- Bait's model no longer renders upside down or offset from its hitbox, its worm animation is slowed down and no longer has all 9 worms wiggling in perfect sync, and its hitbox is now sized to match the model instead of a tiny placeholder box.
- Landed bait is now a proper attackable target with much more health, so it survives as a decoy instead of being an inert prop only piranhas could interact with.
- Declared Fabric API and Architectury API as required runtime dependencies (carried over from Beta 2 for anyone who missed it).

#### Fixed
- Several stray/stale code comments cleaned up and dead legacy mesa feature code removed (no gameplay effect).

#### Beta status
Still a beta release - the Java port remains newer and less battle-tested than the Bedrock addon, so please keep reporting anything that looks wrong on the GitHub issue tracker.

## 3.10.0-beta-2

### ExtraBiomes for Java Edition 3.1.0 Beta 2
### Changes

#### Biomes
##### The Netherlands
- Fixed the netherrack layer not generating any ore - the ore veins were checking for stone instead of the netherrack the biome actually generates.
- The netherrack layer no longer replaces the entire underground column down to bedrock; it's now capped to a shallow band near the surface, with normal stone (and normal caves) resuming below it.
- Unwatered farmland was slowly reverting to dirt and killing the crops on it, which is what made the wheat fields look patchy over time. Added hidden water sources buried under the farmland to keep it hydrated without any visible ponds.
##### Underground Mesa
- Regular vanilla ore (coal, iron, gold, etc.) can now generate alongside the large colored-terracotta veins underground - previously the terracotta banding left ore veins nothing to replace, so mesa/badlands biomes never got any regular ore.
##### General
- Every ExtraBiomes biome now has a proper display name instead of a raw translation key.
- Boulders and stick piles now generate using the same tag-based targeting Underground Jungle vegetation already used (plains/forest/jungle biome tags) instead of being hardcoded onto a fixed list of this mod's own biomes - so vanilla Plains/Forest/Jungle, and any other mod's biome carrying those tags, get them too.

#### Mobs
- Puckoos are now tameable - getting bucked off while riding one builds temper toward taming, the same as a horse.

#### Items & Blocks
- Fixed the worm item's texture (it had a stray extra line baked into the bottom) and gave it a small flipbook animation.
- Worm items can now be right-clicked against a block to place a worm entity, the same way a spawn egg works.
- Fixed the small glow mushroom's item icon, which was missing/broken.
- Pebble and <a href="Other-Items#mossy-pebble">Mossy Pebble</a> blocks now pick-block to their placeable item form instead of the plain block form, and show a proper name instead of a raw key.
- Fixed <a href="Other-Blocks#stick-pile">Stick Pile</a> rotating onto the wrong axis when placed.
- The 9 huge mushroom blocks (blue, purple, yellow, green, cyan, white, black, orange, glow) now only drop themselves with Silk Touch; otherwise they drop a small chance of the matching small mushroom, same as vanilla's mushroom blocks.

#### Recipes
- Pebbles and <a href="Other-Items#mossy-pebble">Mossy Pebbles</a> are now craftable from Cobblestone and <a href="https://minecraft.wiki/w/Mossy_Cobblestone">Mossy Cobblestone</a> (and back).
- <a href="Other-Blocks#stick-pile">Stick Piles</a> are now craftable from 9 sticks (and back).
- Diamond and <a href="Tools-and-Armour#netherite-razor-feather">Netherite Razor Feathers</a> now have crafting recipes.
- <a href="Food#cooked-piranha">Cooked Piranha</a> is now craftable via furnace, smoker, and campfire.
- <a href="Black-Sandstone#sand-and-full-blocks">Black Sand</a> can now be crafted by dyeing a batch of sand black.

#### Achievements
- Added a full advancement tree: taming a Puckoo, obtaining a Worm, collecting a Bucket of Goo, crafting <a href="Mystic-Wood-Set#building-blocks">Mystic Planks</a>, obtaining a <a href="Tools-and-Armour#frog-helmet">Frog Helmet</a>, eating <a href="Food#cooked-piranha">Cooked Piranha</a>, visiting <a href="The-Netherlands">The Netherlands</a> and mining its diamond ore there, and a challenge advancement for visiting every biome this mod adds.

#### Fixed
- Declared Fabric API and Architectury API as required runtime dependencies, so launchers correctly prompt for them instead of players hitting an unexplained crash.

#### Beta status
Still a beta release - the Java port remains newer and less battle-tested than the Bedrock addon, so please keep reporting anything that looks wrong on the GitHub issue tracker.

## 3.10.0-beta-1

### ExtraBiomes for Java Edition - first release

This is the first public release of the Java Edition port of ExtraBiomes, targeting Minecraft 1.20.1 on both **Forge** and **Fabric**.

#### What's included
- 26 new overworld biomes, ported from the Bedrock addon - frozen mesas, jellyfish-filled oceans, a floating Sky City, underground jungles, and more.
- New mobs to go with them: giant tortoises, jellyfish, piranhas, tree frogs, hoppleshrooms, harpies, worms, and puckoos, each with their own spawn eggs.
- New blocks, structures, and loot tables to match.
- World generation is powered by [TerraBlender](https://modrinth.com/mod/terrablender), which is a required dependency on both loaders.

#### Beta status
This is a beta release. The Java port is newer and less battle-tested than the long-running Bedrock addon, so please report anything that looks wrong - missing biomes/features, generation issues, crashes - on the GitHub issue tracker.
