[Versions](Versions) › Minecraft Versions

The Java mod is built separately for each Minecraft version. This is what you get on each one, newest first.

| Minecraft | Loaders | Latest release | Newer beta | Differences from the newest version |
|---|---|---|---|---|
| **26.4.1** | Fabric, NeoForge | 3.20.0 |  | Same blocks and items |
| **26.4** | Fabric, NeoForge | 3.20.0 |  | Same blocks and items |
| **26.3** | Fabric, NeoForge | 3.10.0 | 3.20.0-beta-5 | Same blocks and items |
| **26.2** | Fabric, NeoForge | 3.10.0 | 3.20.0-beta-5 | Same blocks and items |
| **26.1.2** | Fabric, NeoForge | 3.10.0 | 3.20.0-beta-5 | Same blocks and items |
| **1.21.11** | Fabric, NeoForge | 3.10.0 | 3.20.0-beta-5 | Same blocks and items |
| **1.21.10** | Fabric, NeoForge | 3.10.0 | 3.20.0-beta-5 | Same blocks and items |
| **1.21.8** | Fabric, NeoForge | 3.10.0 | 3.20.0-beta-5 | No shelves |
| **1.21.5** | Fabric, NeoForge | 3.10.0 | 3.20.0-beta-5 | No shelves |
| **1.21.4** | Fabric, NeoForge | 3.10.0 | 3.20.0-beta-5 | No shelves |
| **1.21.3** | Fabric, NeoForge | 3.10.0 | 3.20.0-beta-5 | No shelves |
| **1.21.1** | Fabric, NeoForge | 3.10.0 | 3.20.0-beta-5 | No shelves |
| **1.20.6** | Fabric, NeoForge | 3.10.0 | 3.20.0-beta-5 | No shelves |
| **1.20.4** | Fabric, NeoForge | 3.10.0 | 3.20.0-beta-5 | No shelves |
| **1.20.2** | Fabric, NeoForge, Forge | 3.10.0 | 3.20.0-beta-5 | No shelves |
| **1.20.1** | Fabric, Forge | 3.10.0 | 3.20.0-beta-5 | No shelves |

The differences column compares the blocks and items in each version's code. A version can have something in its code that has only shipped in a beta so far.

## Version-specific changes

Changes from the changelogs that only applied to some Minecraft versions.

- **v3.10.0:** On the surface there are crevasses with snow bridges, and meltwater streams ending in plunge pools, some with geysers of potent sulfur (26.2 and up). Streams can sink into shafts that bore down through the ice into large chambers. The water is a clear pale blue.
- **v3.10.0-beta-9:** Meltwater streams run downhill across the glacier. Most end in a plunge pool, and around half of those have a geysers using the new potent sulfur (only on 1.26.2 and up).
- **v3.10.0-beta-9:** Added support for Minecraft 1.21.8, 1.21.10, 1.21.11, 26.1.2, 26.2 and 26.3 meaning that the mod now supports all versions from 1.20.1 (The latest version when I started development) all the way up too the current game release :D
- **v3.10.0-beta-12:** Fixed a bug with saplings not growing on 26.3 (and added a regression test to catch this in the future)
- **v3.20.0:** The <a href="Tools-and-Armour#frog-helmet">Frog Helmet</a> now has its intended durability of 325, up from 55 (1.21.3 and up). ([#562](https://github.com/finleyaubin/ExtraBiomes/issues/562))
- **v3.20.0:** The <a href="Tools-and-Armour#frog-helmet">Frog Helmet</a> now gives Water Breathing and Jump Boost when worn (1.21.4 and older, where it gave neither), and gives Jump Boost even if you already have Water Breathing. ([#563](https://github.com/finleyaubin/ExtraBiomes/issues/563))
- **v3.20.0:** Fixed shelves not burning on NeoForge (1.21.10 and up). ([#557](https://github.com/finleyaubin/ExtraBiomes/issues/557))
- **v3.20.0:** Fixed leaves not being quicker to break with a hoe on 1.21.4 and older.
- **v3.20.0:** **Gradle** updated to 9.9.4 (8.14.9 on 1.20.1), fixing several published [Gradle security advisories](https://github.com/gradle/gradle/security/advisories), including [CVE-2026-22865](https://github.com/gradle/gradle/security/advisories/GHSA-mqwm-5m85-gmcv) and [CVE-2026-22816](https://github.com/gradle/gradle/security/advisories/GHSA-w78c-w6vf-rw82) on 1.20.1. ([#497](https://github.com/finleyaubin/ExtraBiomes/issues/497))
- **v3.20.0:** **NeoForge** builds now use a patched version where one is available, for [GHSA-w776-qpv9-86xq](https://github.com/neoforged/NeoForge/security/advisories/GHSA-w776-qpv9-86xq), [GHSA-cpm9-qrxg-6x27](https://github.com/neoforged/NeoForge/security/advisories/GHSA-cpm9-qrxg-6x27) and [GHSA-xmvj-vxj4-4846](https://github.com/neoforged/NeoForge/security/advisories/GHSA-xmvj-vxj4-4846). No patched version is listed yet for 1.20.2, 1.21.10 or 26.4. ([#498](https://github.com/finleyaubin/ExtraBiomes/issues/498))
- **v3.20.0-beta-2:** Fixed leaves not being quicker to break with a hoe on 1.21.4 and older.
- **v3.20.0-beta-4:** **Gradle** updated to 9.9.4 (8.14.9 on 1.20.1), fixing several published [Gradle security advisories](https://github.com/gradle/gradle/security/advisories), including [CVE-2026-22865](https://github.com/gradle/gradle/security/advisories/GHSA-mqwm-5m85-gmcv) and [CVE-2026-22816](https://github.com/gradle/gradle/security/advisories/GHSA-w78c-w6vf-rw82) on 1.20.1. ([#497](https://github.com/finleyaubin/ExtraBiomes/issues/497))
- **v3.20.0-beta-4:** **NeoForge** builds now use a patched version where one is available, for [GHSA-w776-qpv9-86xq](https://github.com/neoforged/NeoForge/security/advisories/GHSA-w776-qpv9-86xq), [GHSA-cpm9-qrxg-6x27](https://github.com/neoforged/NeoForge/security/advisories/GHSA-cpm9-qrxg-6x27) and [GHSA-xmvj-vxj4-4846](https://github.com/neoforged/NeoForge/security/advisories/GHSA-xmvj-vxj4-4846). No patched version is listed yet for 1.20.2, 1.21.10 or 26.4. ([#498](https://github.com/finleyaubin/ExtraBiomes/issues/498))
- **v3.20.0-beta-5:** The <a href="Tools-and-Armour#frog-helmet">Frog Helmet</a> now has its intended durability of 325, up from 55 (1.21.3 and up). ([#562](https://github.com/finleyaubin/ExtraBiomes/issues/562))
- **v3.20.0-beta-5:** The <a href="Tools-and-Armour#frog-helmet">Frog Helmet</a> now gives Water Breathing and Jump Boost when worn (1.21.4 and older, where it gave neither). ([#563](https://github.com/finleyaubin/ExtraBiomes/issues/563))
- **v3.20.0-beta-5:** Fixed shelves not burning on NeoForge (1.21.10 and up). ([#557](https://github.com/finleyaubin/ExtraBiomes/issues/557))
