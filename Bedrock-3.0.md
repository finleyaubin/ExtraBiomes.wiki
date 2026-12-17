[Changelog](Changelog) › [Bedrock Changelog](Bedrock-Changelog) › Bedrock 3.0

## 3.0.0

This is a massive release: the entire Bedrock add-on has been rebuilt for the **1.20.100+ / 1.21 world generation format**, and the Sky City has been completely reworked from a noise-based hack into a proper jigsaw structure. Alongside the rewrite, one new biome and dozens of bug fixes have landed.

##### Overview
Every biome, block, wood type, and structure has been migrated to Mojang's modern world generation and item/block format. Expect world generation to feel similar overall, but with far more stable biomes, working wood sets, and a Sky City that no longer desyncs from its clouds.

##### New Biomes
- **<a href="Deep-Dark-Green">Deep Dark Green</a>** — a <a href="https://minecraft.wiki/w/Deep_Dark">Deep Dark</a> sub-biome carrying the jungle tag, enabling Ancient City / underground jungle combos.
- **The <a href="Grand-Oasis">Grand Oasis</a>** - A desert biome with red sand stypes on the ground and palm trees.

##### Sky City — Full Rework
- Replaced the old noise-based floating island system with a **jigsaw structure set**, as oposed too the old noise based generation sustem.
- Every city piece now has matching cloud structures attached via jigsaw sockets, with 3 cloud variants per piece for visual variety.
- Sky City now only spawns above hills/mountains; islands are bigger, clouds bushier, and new path shapes were added.
- Spawn point always starts at the fountain (guaranteed reachable); fountain water now flows to ground level with cave vines underneath.
- Dense clouds now give you a soft landing.
- Removed all legacy sky city structures, feature rules, and orphaned "leveller" entity/structures.

##### World Generation
- All 24+ biomes migrated to the new format and generating correctly again.
- removed the  old Desert Hills.
- <a href="Floating-Jungle">Floating Jungles</a> and cold mesa plateau's now spawns on mountain peaks.
- Moorlands now generates dry grass, tall grass, and mud.
- Ice spikes hardcoded as structures to generate in <a href="Taiga-Spikes">Taiga Spikes</a> biomes.
- Refreshed visuals added missing client-side biome colors across the board.
- Fixed Netherlands ore distributions, grass, and colors; fixed boulder/stick-pile/oasis-puddle placement scatter.

##### New Blocks / Items
- Completed **Gilded Sky wood set** (stripped variants, full plank chain, fence gate recipe).
- **<a href="The-Netherlands">The Netherlands</a> gold ore** is now a real block with its own texture/identifier/loot table; fixed nether ore mining speeds.
- All textures namespaced `extrabiomes_` to avoid cross-addon collisions.
- Palm, Mystic, and Sky wood sets reworked and functional, including waterlogging.
- Palm saplings have a custom model and grow correctly; palm/mushroom blocks break on water contact.
- <a href="Palm-Wood-Set#tree-logs-and-wood">Palm leaves</a> decay correctly and persist after placement.
- Fixed dense cloud brick slabs/stairs, mushroom loot tables, pebbles, and stick pile rotation.

##### Mobs / Entities
- Fixed hoppleshroom (renamed from "Hopping Spore") spawning and added a glow color variant.
- Giant tortoises now grow up and breed correctly.
- Fixed piranha "dead" state, worm rain-transformation, jellyfishing nets/jam, and throwable items (pebbles/bait).
- Fixed razor feather items.
- Dogs restored to current animation/personality format.

##### Scripting / Data Fixes
- Fixed wood-type extraction bug in door/stripping scripts, copy-paste bug in stairs script, leaf-decay state handling, item menu categories, duplicate windmill identifier, and inverted lapis ore rolls.
- Migrated all legacy `/run` command events to the modern command-queue format.

##### Behind the Scenes
- CI/CD now auto-builds the `.mcaddon` and publishes to CurseForge, with version numbers derived from git release tags (including beta handling).

## 3.0.0-beta-5

#### What's Changed
* Used Claude to run Static code analysis on the project to find bugs and fix them, ready for the next major release. bugs found and fixed across a few areas of the codebase  by https://github.com/finleyaubin/ExtraBiomes/pull/31
* added Gilded Sky Stripped logs and Stripped wood
* added texture for netherlands gold


**Full Changelog**: https://github.com/finleyaubin/ExtraBiomes/compare/Bedrock-V3.0.0-beta-4...Bedrock-V3.0.0-beta-5

## 3.0.0-beta-4

### Changes
#### Biomes
<img width="100%" alt="deep dark green" src="https://github.com/user-attachments/assets/da935ea9-fd97-4cab-81fa-d1a17d92356b"/>

- New biome added, the deep dark green, which is a sub biome too the deep dark where the deep dark has spread into an underground jungle. this was something that I saw happen in a very specific circumstance by accident in early beta builds of the wild update, and I found it to be really quite beautiful, and So now I have turned it into an actual biome that everyone can experience
- Updated biome tags for all biomes to fix mob spawning issues in some biomes, and too allow the right mob variants  to spawn.
#### blocks
- updated grass stone too a newer format version too fix an issue with the randomised texture.
#### Scripting
- Fixed the out of bounds error that would happen at the top or bottom of the world caused by the dense clouds slow fall effect.

## 3.0.0-beta-3

### Changes
#### the sky city
<img width="100%" alt="Screenshot_2026-07-04_10-47-57" src="https://github.com/user-attachments/assets/a932d251-3b90-4fa4-adb7-59b75ebf1b0e" />
- new paths and decorations
- now generates over only hills and mountains
- water now flows down from fountains
- made the floor more solid

#### Visuals
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/b1bc4e72-f2e8-43f5-b53d-590a0ea89c8d" />
updated the Netherlands biome colours to a nice green with orange folage as opposed to the nether like the red it was before as I don't think that worked too well.

#### CI/CD
new tags now automatically upload too curseforge.

## 3.0.0-beta-2

### ExtraBiomes 3.0.0 Beta 2
---
#### Sky City Rework

- Removed the old noise-based sky island system (feature-based cloud placer, leveller rule, and the sky_city_placer.js runtime hack) — sky city placement is now driven entirely by a worldgen structure set, so the city and clouds can no longer desync
- Added new sky city structures and removed the old ones
- Sky city structures now generate successfully (previously untested)
- Made clouds bushier
- Explored experimental jigsaw placement for the sky city (still untested)
- Updated sky city block and structure loading

#### Mobs

- Fixed the dog model/animation issue (turned out to be a launcher problem, not an ExtraBiomes bug) and re-added the dog model on the latest format version
- Added new dog personality features (wearable hats coming soon)
- Fixed razor feather items

#### Blocks & Items

- Implemented a custom jungle moss feature to fix vanilla moss becoming unavailable for use in addons
- Fixed jellyfishing nets and jellyfish jam
- Fixed throwable items (pebbles and bait)
- Moved all item/block textures to the extrabiomes namespace to prevent compatibility issues with other addons
- Fixed several item menu category issues

#### Biomes

- Added client-side biome colours for every biome, including the Moorlands and <a href="Shattered-Swamp">Shattered Swamp</a>

#### Codebase & Misc

- Migrated all legacy run-command events to the new queue-command format
- Cleaned up formatting in Main.js
- Fixed a typo in the Forge directory name
- Overhauled the README with a fuller description, mob showcase, and download links

#### CI/CD

- Multiple updates to the GitHub Actions workflow for building the .mcaddon package

⚠️ Known Issues

- Razor feather entities don't yet drop items when they land

---
Full changelog: Bedrock-V3.0.0-beta1...Bedrock-V3.0.0-beta-2


**Full Changelog**: https://github.com/finleyaubin/ExtraBiomes/compare/Bedrock-V3.0.0-beta1...Bedrock-V3.0.0-beta-2

## 3.0.0-beta1

### ExtraBiomes 3.0.0 Beta 1
3.0.0 Is the first beta release for the next version of Extrabiomes for Bedrock.
This is the first beta on Bedrock with custom biome support, following the addition of caves and cliffs, as custom biomes were previously disabled between these updates.

#### The purpose of this beta
Now that I have a working prototype for modern Minecraft Bedrock, I would like some feedback, **mainly on how biome size, placement feel, and freqency** as the way custom biomes generate has been changed to a system where I have to manually override areas in vanilla biomes as opposed to having them generate alongside vanilla biomes, which has some undesired effects like weird blending between biomes, there is nothing I can do about this.

#### Changes
- All Biomes now generate again! :D
- All Block Events have been updated to use the JavaScript API as opposed to the JSON-based event system
- <a href="Clouds#dense-cloud">Dense Clouds</a> and their variants now break a player's fall.
- Removed all river biomes as river transformations no longer work :(
- removed variants of biomes that were just height changes, and either consolidated them into single biomes, had them replace things like mountains, or removed them.
- Redesigned the <a href="Shattered-Swamp">Shattered Swamp</a>:<img width="100%" alt="Screenshot_20251019_103906" src="https://github.com/user-attachments/assets/b78f75cd-1b9a-4cab-8316-c5a6e800ba11" />
- added dry grass and mud too the moorlands: <img width="100%" alt="Screenshot_20251019_105954" src="https://github.com/user-attachments/assets/fd7e470a-454c-415c-8537-9b8cd6f10689" />
-  <a href="Shattered-Taiga-Spikes">Shattered Taiga Spikes</a> now use structures for the ice spikes, as vanilla Ice spikes no longer seem to generate in custom biomes. Also added a super tall variant <img width="100%" alt="Screenshot_20251019_132748" src="https://github.com/user-attachments/assets/e3557f54-7f9b-439a-ace3-ef5dea2d46e3" />
- The Floating jungle will now generate on warm mountain peaks around the world, as opposed to before, where it was a very tall flat biome that would create a cliff face in jungles.
- Unfortunately, due to the new world gen changes, the Netherlands can no longer be completely flat, and hills will generate, and the netherack generation below only goes down a few blocks now  :( <img width="100%" alt="Screenshot_20251019_133802" src="https://github.com/user-attachments/assets/eb7311e8-4054-40d9-8e5d-79f64b40afc0" />
- Simmarly the mutated variant of the Netherlands also is not completely flat, which introduces blocky generation hills which may need addressing <img width="100%" alt="Screenshot_20251019_134336" src="https://github.com/user-attachments/assets/01d9f80f-eecc-40aa-963e-b37b0424f6bb" />
- added A new biome, the <a href="Grand-Oasis">Grand Oasis</a>  <img width="100%" alt="Screenshot_20251019_134912" src="https://github.com/user-attachments/assets/efb0a0b4-82e4-43e1-a73c-52fd8d378771" />
- Added a new palm tree shape, and made a new palm leaves texture <img width="100%" alt="Screenshot_20251019_135144" src="https://github.com/user-attachments/assets/96bb0223-acbf-44ae-9649-f0fa1a2f70ea" />
- Renamed Hopping Spore to Hoppleshroom

#### Known Issues
- Client Side biome features need updating to the new format (grass colour, fog water colour, etc.)
- Vanilla Animal variant tags need adding to custom biomes.
- I have not addressed Items or entities yet. And so Lots of item interactions are broken, mainly shooting, and due to overrides made on a previous version, vanilla wolves will not have their variants or be able to wear wolf armour currently.
- Sky islands currently generate, but  Sky Cities do not

**Full Changelog**: https://github.com/finleyaubin/ExtraBiomes/compare/Bedrock-V2.0.2...Bedrock-V3.0.0-beta1
