[Changelog](Changelog) › [Java Changelog](Java-Changelog) › Java 3.20

## 3.20.0-beta-3

### ExtraBiomes for Java Edition v3.20.0 Beta 3
This beta adds Minecraft 26.4 support and also adds lots of improved functionality with other mods in areas that were previously lacking. ExtraBiomes' biomes, ores, sand and food now describe themselves in more shared convention tags that other mods read, so mobs, structures, machines and recipes from other mods treat them like the vanilla equivalents without needing any special support for ExtraBiomes.

### Changes

#### Minecraft 26.4
ExtraBiomes now runs on Minecraft 26.4, on Fabric and NeoForge, and puts 26.4's new icy blocks and mob to use. These additions are for 26.4 only.

##### Taiga Spikes and Shattered Taiga Spikes (26.4 only)
<img width="100%" alt="2026-12-13_18 58 34" src="https://github.com/user-attachments/assets/1ce0cf15-c12b-454d-a843-823cfbdff046" />

- ice crystals are scattered across the ground.
- icicles between 1 and 5 blocks tall now generate on the surface.
- Icicles now hang from overhangs.

##### Glacier (26.4 only)
<img width="100%" alt="shattered Taiga spikes with icicles and Ice Crystals on the ground" src="https://github.com/user-attachments/assets/c46bae75-b8fd-4ab8-b4ba-e01ec7ab2c07" />

- The glacier's caves now have clusters of icicles and ice crystals.
- The frostbite now spawns in the Glacier, both on the surface and in its caves.

#### Mod Compatibility
##### Biome Tags
All biomes are now listed with more biome tags like:
- **Climate:** hot, cold, temperate, wet and dry
- **Plants:** dense or sparse vegetation, coniferous and jungle trees
- **Terrain:** desert, sandy, plains, snowy, icy, plateau, lush
- **Mood:** magical, rare, spooky, dead, aquatic, floral

Mods that spawn mobs, or place structures/features based on these tags can now do so in the biomes added by ExtraBiomes.
an example is this road runner from alex's mobs spawning natually in the grand oasis:
<img width="100%" alt="A road runner in a grand oasis" src="https://github.com/user-attachments/assets/8749d70e-24e1-492d-b225-d136821d1ae6" />

##### Block Tags
<img width="100%" alt="Recipes using black sand via the sands tag" src="https://github.com/user-attachments/assets/86a052cb-1f44-457a-986f-a6f19f7fb70c" />

- The Nether ores now count as the matching coal, copper, diamond, emerald, iron, lapis and redstone ores, and as ores found in netherrack, so other mods' machines and recipes accept them.
- Black sand is now a "#sand", and the black sandstone blocks, slabs and stairs are now "#sandstone", so they work in other mods sand and sandstone recipes as shown above.
- when used with stable (the backend for create aeronautics), dense cloud blocks will now all be treated as lighter than air and will float 

##### Food
<img width="100%" alt="Farmers delight recipes using raw piranha " src="https://github.com/user-attachments/assets/a8616479-6199-43c9-b5a4-b2937d7a5c1b" />

- Frog's legs and piranha (raw and cooked) are now tagged as raw/cooked meat and raw/cooked fish, so cooking mods and food mods treat them as such.
- Piranha (raw and cooked) now also count as fish. Piranha and frog's legs (raw and cooked) now count as food for wolves and as animal food. Raw piranha is also a safe raw fish, since it has no bad effects.

##### Mob variants
<img width="100%" alt="cold mobs spawned in a larch forest" src="https://github.com/user-attachments/assets/a68cf957-9931-4ff9-a4b3-06b951afba50" />

- Cows, pigs and chickens can now spawn with their cold coat in the cold ExtraBiomes biomes (Glacier, the <a href="Taiga-Spikes">Taiga Spikes</a>, <a href="Larch-Forest">Larch Forest</a> and <a href="Volcanic-Moss-Tundra">Volcanic Moss Tundra</a>) and with their warm coat in the hot ones (the deserts, <a href="Grand-Oasis">Grand Oasis</a>, <a href="Charred-Forest">Charred Forest</a> and the ocean and island biomes). The jungle and mesa biomes already got warm coats, so the <a href="Cold-Mesa">Cold Mesas</a> and <a href="Deep-Dark-Green">Deep Dark Green</a> have a mix of cold and warm.
- rabbits now spawn in <a href="Desert-Bryce">Desert Bryce</a>, and the zombie nautilus gets its coral look in the warm ocean biomes.
- Wolves in the ExtraBiomes taiga biomes now get their own coats instead of all being the default pale wolf: chestnut wolves in the <a href="Taiga-Spikes">Taiga Spikes</a>, ashen wolves in the <a href="Shattered-Taiga-Spikes">Shattered Taiga Spikes</a> and snowy wolves in the <a href="Larch-Forest">Larch Forest</a>.

#### Fixes
- ExtraBiomes wooden fences are tagged as wooden fences again, so they connect to vanilla wooden fences.

## 3.20.0-beta-2

### ExtraBiomes for Java Edition v3.20.0 Beta 2
This beta introduces some new desert temple structures in the 4 desert like biomes, as well as a redesign of the future desert
and adding some more vanilla features into the biomes added by the mod

#### New Structures
4 New desert temple structures have been added to ExtraBiomes as shown below:

Each temple chest has the normal desert pyramid loot, plus 1-3 extra picks from that temple's own list. Suspicious sand also has each temple's themed finds.

##### Volcanic Moss Tundra temple
<img width="100%" alt="The VMT Temple" src="https://github.com/user-attachments/assets/d89b432f-4e2d-4917-b81f-e28501427d54" />


- The VMT gets a black sandstone and moss structure with a moss carpet on the floor inside.
- Extra chest loot: blackstone, obsidian, flint, coal, magma cream, blaze powder, fire charges, moss blocks, pebbles, mossy pebbles, and rarely netherite scrap.
##### Desert Bryce temple 
<img width="100%" alt="The Desert Bryce Temple" src="https://github.com/user-attachments/assets/5e96d710-0b3a-4993-b621-9a269adce460" />


- The <a href="Desert-Bryce">Desert Bryce</a> temple has 4 towers as opposed to vanilla's 2, and is covered in dripstone spikes.
- Extra chest loot: pointed dripstone, dripstone blocks, packed mud, mud bricks, clay balls, bricks, raw copper, amethyst shards, and Archer, Miner and Prize pottery sherds.

##### Grand Oasis temple
<img width="100%" alt="The Grand Oasis Temple" src="https://github.com/user-attachments/assets/fde6b914-ce63-4ed8-8359-86c3fe0a6aa0" />


- The grand oasis temple is made of red sandstone, on the inside is a water pool at the back.
- Extra chest loot: palm saplings, melon seeds, sugar cane, cactus, lily pads, sea pickles, pufferfish, lapis lazuli, nautilus shells, and rarely a <a href="https://minecraft.wiki/w/Heart_of_the_Sea">Heart of the Sea</a>.

##### Future Desert temple
<img width="100%" alt="The Future Desert Temple" src="https://github.com/user-attachments/assets/0c5d120c-84ec-4dcb-9421-c8631486a003" />


- The future desert has a quartz and light grey vibe, lit with sea lanterns.
- Extra chest loot: redstone dust, repeaters, comparators, nether quartz, glowstone dust, copper ingots, iron nuggets, amethyst shards, clocks, spyglasses, Bottles o' Enchanting, ender pearls, and rarely netherite scrap.


#### Vanilla Structure Placement 
More vanilla structures can now generate in ExtraBiomes biomes:
<img width="100%" alt="" src="https://github.com/user-attachments/assets/d9c32f29-4e44-4efc-a0ef-60741abb37e6" />


- **Trial Chambers:** every ExtraBiomes biome except <a href="Deep-Dark-Forest">Deep Dark Forest</a> and <a href="Deep-Dark-Green">Deep Dark Green</a>.
- **Ancient Cities:** <a href="Deep-Dark-Green">Deep Dark Green</a> (this is a bug fix, but I hadn't caught it as the deep dark green often spawns next to the deep dark so ancient cities can spill into the deep dark green).
- **Swamp Huts:** <a href="Shattered-Swamp">Shattered Swamp</a> and <a href="Mystic-Forest">Mystic Forest</a>.
- **Jungle Temples:** <a href="Jungle-Marsh">Jungle Marsh</a>, <a href="Jungle-Pillars">Jungle Pillars</a> and <a href="Fungle-Jungle">Fungle Jungle</a>.
- **Igloos:** <a href="Taiga-Spikes">Taiga Spikes</a>, <a href="Shattered-Taiga-Spikes">Shattered Taiga Spikes</a> and Glacier.
- **<a href="https://minecraft.wiki/w/Warm_Ocean">Warm Ocean</a> Ruins:** <a href="Jellyfish-Fields">Jellyfish Fields</a> and <a href="Tropical-Island">Tropical Island</a>.
- **Pillager Outposts:** Moorlands and <a href="Larch-Forest">Larch Forest</a>.
- **Abandoned Camps:** <a href="Larch-Forest">Larch Forest</a> (taiga style) and <a href="Shattered-Swamp">Shattered Swamp</a> (swamp style).
- **Trail Ruins:** <a href="Larch-Forest">Larch Forest</a>, as well as <a href="Deep-Dark-Forest">Deep Dark Forest</a> which already had them.
- **Plains Villages:** <a href="The-Netherlands">The Netherlands</a> and <a href="The-Netherlands-Mutated">The Netherlands Mutated</a>.
- **Strongholds:** <a href="Volcanic-Moss-Tundra">Volcanic Moss Tundra</a>, which was missing them before.

#### Biomes
##### Biome Placement
Biome sizes and placement have been rebalanced. These changes only show up in newly generated chunks.

- Rivers now flow through ExtraBiomes biomes instead of being painted over. Moorlands is the exception, so it stays vast.
- Fixed some biomes generating as blocky, chunk shaped patches when contested with some vanilla biomes, most noticeably this occurred in <a href="Jellyfish-Fields">Jellyfish Fields</a> and Moorlands, before shown here:
<img width="100%" alt="patchy-jellyfish-fields" src="https://github.com/user-attachments/assets/f8968977-e59f-470f-b6d0-25c23c433ec6" />
- Fixed <a href="Lush-Mesa">Lush Mesa</a> and <a href="Mystic-Forest">Mystic Forest</a> barely generating, both are now much more common.
- Glacier, <a href="The-Netherlands">The Netherlands</a>, <a href="Tropical-Island">Tropical Island</a> and <a href="Deep-Dark-Forest">Deep Dark Forest</a> are about a quarter smaller.
- Several biomes are bigger or easier to find, including <a href="Desert-Bryce">Desert Bryce</a>, <a href="Cold-Mesa-Bryce">Cold Mesa Bryce</a>, <a href="Lush-Mesa-Bryce">Lush Mesa Bryce</a>, <a href="Jungle-Pillars">Jungle Pillars</a>, <a href="Shattered-Swamp">Shattered Swamp</a>, <a href="Taiga-Spikes">Taiga Spikes</a>, <a href="Fungle-Jungle">Fungle Jungle</a>, <a href="Charred-Forest">Charred Forest</a>, the <a href="Future-Desert">Future Desert</a>, Moorlands and <a href="Jellyfish-Fields">Jellyfish Fields</a>.
- <a href="Grand-Oasis">Grand Oasis</a>, <a href="The-Netherlands-Mutated">The Netherlands Mutated</a> and <a href="Jungle-Marsh">Jungle Marsh</a> are slightly smaller.

##### The Future Desert
The <a href="Future-Desert">Future Desert</a> has had some improvements to try make it more interesting.
<img width="100%" alt="The Circuit board design projected onto the floor of the future desert" src="https://github.com/user-attachments/assets/11223dd3-8997-4a0b-8913-a66fb9fa315e" />


**Circuit Board**
- The future desert now has a circuit board design on the surface.
- Each board has chips sitting above the ground and traces embedded in the surface.
- The chips have deepslate housings and quartz pins which sit on copper pads, as well as centres filled randomly with: redstone, gold, honey, glowstone, sea lantern or slime blocks.
- Each circuit has two or three chips joined by bundles of copper traces.
- Loose traces end in copper or sea lantern pads.

**Future Tree Structure**
- Fixed a bug where they would be embedded one block in the ground.
- Made them slightly more common, and they no longer generate in water.

**Terrain** 
- White concrete replaces white concrete powder at or below water level, this stops block updates to concrete powder blocks in water from causing huge conversions from powder to concrete.

#### Blocks
- Leaves and saplings can now be composted.

#### Textures
<img width="100%" alt="All blocks with PBR on " src="https://github.com/user-attachments/assets/5d783b4a-d686-446d-b344-99206eeef1d3" />


- Improved Normal and height maps (the textures that shaders will use to determine material and height properties) by using a python script that called an ollama vision model for each texture and generated a json mapping file, then used the mappings to programmatically generate height and normal maps (I also did some cleanup by hand)
- This also added support for entities too which were missing before.
- Gilded Sky gold now shines evenly without looking like a mirror.

#### Fixes
- Reduced the sky saplings growth check area as it was way too large and made it hard to farm.
- Fixed leaves not being quicker to break with a hoe on 1.21.4 and older.
- <a href="Grand-Oasis">Grand Oasis</a> bones generate again.
- Fixed stone pillars, Bryce pillars and underground jungle grass reaching too far during world generation, which logged errors.
- Fixed grass generating underwater at the edges of <a href="Lush-Mesa">Lush Mesas</a>, the floor there is now gravel.
- Fixed podzol, mud, coarse dirt and mycelium patches generating underwater in Moorlands, <a href="Larch-Forest">Larch Forest</a> and <a href="Fungle-Jungle">Fungle Jungle</a>.

## 3.20.0-beta-1

### ExtraBiomes for Java Edition v3.20.0 Beta 1
The first beta of the next big update! This one brings a brand new <a href="Larch-Forest">Larch Forest</a> biome with its own wood set, shelves for all of extrabiome's wood types, a reworked <a href="Desert-Bryce">Desert Bryce</a>, Welsh translations 🏴󠁧󠁢󠁷󠁬󠁳󠁿, and some mob animation fixes to get closer to the Bedrock version :)
### Changes

#### World Generation
##### Larch Forest
<img width="100%" alt="Larch Forest" src="https://github.com/user-attachments/assets/4f81362d-56f7-42a0-a5ca-6d918fa20420" />

- New biome: the **<a href="Larch-Forest">Larch Forest</a>**. It generates in the frozen TerraBlender region, on the same cold climate as vanilla Groves, but without being frozen.
- Larch trees have their own custom shape: a pointed spire on top, branches that widen as you go down, and drooping tips. There are tall and young variants too.
- Larch leaves change colour depending on where they are. The biome's temperature decides whether they're gold or green, and their position in the world picks the exact shade, so a forest blends from one colour into the other.
- The forest mixes larches with spruce and pine, opens up into meadow clearings, and is scattered with young conifers, dry grass, mossy rocks, snow patches and patches of podzol and coarse dirt.
- Features you'd find left behind by a glacier: big erratic boulders and meltwater erosion.

##### Desert Bryce
<img width="100%" alt="Desert Bryce" src="https://github.com/user-attachments/assets/6e75e1ad-5828-4bab-a946-150c39155acd" />

- <a href="Desert-Bryce">Desert Bryce</a> has been reworked. The pillars are now smooth sandstone with occasional bands of sandstone, dripstone and white terracotta, a sand cap on top, and they're taller.
- The biome now has the vanilla desert mobs, desert music and a dusty fog.
- The ground has patches of packed mud and exposed sandstone, and pointed dripstone spikes grow out of the packed mud.

#### Blocks
##### Larch Wood
<img width="100%" alt="Larch wood set" src="https://github.com/user-attachments/assets/81343f3b-f3a7-4434-83ef-a3242b644f40" /> 

- A full new wood set for larch: logs, wood, stripped logs and wood, planks, stairs, slabs, fences, gates, doors, trapdoors, buttons, pressure plates, signs, hanging signs, boats, chest boats, a shelf, and larch leaves and saplings so you can grow your own.
###### Larch Leaves
<img width="100%" alt="Larch Leaves" src="https://github.com/user-attachments/assets/d0944548-0b72-4893-8307-1b169f816c38" />

- larch leaves will change colour based on their position in the world, allowing a range of colours in the larch forest.

##### Shelves

<img width="100%" alt="Shelves" src="https://github.com/user-attachments/assets/492dcf03-bcd9-41f8-870a-639d1bdf770c" />

- Added wooden shelves for Mystic, Sky, Palm and Gilded Sky wood. They work just like the vanilla shelves.

##### Textures
<img width="100%" alt="Updated sky textures" src="https://github.com/user-attachments/assets/91c04221-474a-4d05-bc35-f6a9d3931116" />

- Sky and Gilded Sky wood textures have more contrast so the grain stands out better.

#### Mobs
##### Treefrogs
- Treefrogs now swim properly with a breaststroke, surging forward each time they kick, instead of leaping off the surface of the water.
- Treefrogs can now hop out of water, rather than bobbing in place.
- The jump animation now plays at the same speed as on Bedrock.

##### Jellyfish
- Jellyfish now have a 30 second cooldown after being milked, matching Bedrock.

##### Worms
- Updated the worm breeding easter egg... I'll let you find out what it does ;)

#### Food
- Food stats now match the Bedrock version:
  - Frog's Legs and Cooked Frog's Legs are a bit more filling.
  - Piranha and <a href="Food#cooked-piranha">Cooked Piranha</a> restore more hunger.
  - Jellyfish Jam is now a filling drink, and it **cures** poison instead of giving it to you.

#### Languages
- Added Welsh language support 🏴󠁧󠁢󠁷󠁬󠁳󠁿!
- Every missing translation has been filled in. 211 block, item, biome and advancement names only existed in English, and they're now translated into all 26 other languages.
- Fixed the British English Lang file's path, it was named ```en_uk``` rather than ```en_gb```  

#### Fixes
- Fixed a bug in door generation that could make door textures appear inverted.
- On 26.3, Moorlands tall grass wasn't generating, and structures, larch erratics and meltwater erosion weren't treating grass, podzol and mud as soil. This was because Minecraft 26.3 changed what counts as dirt, and it's now fixed.
- Using a bottle on a jellyfish during its milking cooldown no longer fills the bottle with water.
- Fixed an issue with the moorelands generating grass underground.

#### Regression Tests
- The treefrog swim gametest now checks that the frog paddles to the bank without leaping off the water.
- Fixed the glacier gametest so it still finds the glacier now that <a href="Larch-Forest">Larch Forests</a> can push it onto a mountaintop.
