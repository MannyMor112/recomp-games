# Recompiled Games

Playable Android builds of PC games, ported by static recompilation or, for the Digimon game, by moving it to Unity's own Android player:

- **Serious Sam II** (October 2005 Demo 2) — build 17 APK (automatically downloads and verifies the four Demo 2 `.gro` files in the background on first launch)
- **Alien Arena 7.71.3** — build 6 APK (self-contained with full game data)
- **The Colonists 1.9.25** — not available for download: it is a paid game
- **Far Cry (2004)** — app 0.5 APK (34 MB; needs your own Far Cry copy on GOG and signs in on first start to download about 2.6 GB of game data; unofficial fan port)
- **TMNT 2: Battle Nexus (2004)** — build 4 APK (13.4 MB; downloads 1.7 GB of game data on first start; unofficial fan port)
- **Project Digimon Rumble Arena Remake v1.17** — build 6 APK (55 MB; downloads 3.2 GB of game data on first start; fan-made game; needs a phone that still runs 32-bit apps)

**Download page:** <https://mannymor112.github.io/recomp-games/#downloads>

**Store app:** [version 1.0.0](https://github.com/MannyMor112/recomp-games/releases/download/store-v1/store-1.apk) installs the games in its list and keeps them up to date; Alien Arena, Far Cry, TMNT 2 and Digimon are in it. Source: [`arm64-game-port/store`](https://github.com/MannyMor112/arm64-game-port/tree/main/store). `store/` and `docs/store/` hold the game list.

**Release assets:** [`games-v1`](https://github.com/MannyMor112/recomp-games/releases/tag/games-v1), [`tmnt2-build4`](https://github.com/MannyMor112/recomp-games/releases/tag/tmnt2-build4), [`digimon-v1.17-build1`](https://github.com/MannyMor112/recomp-games/releases/tag/digimon-v1.17-build1) and [`far-cry-v5`](https://github.com/MannyMor112/recomp-games/releases/tag/far-cry-v5)

## Files

| File | Size | SHA-256 |
|---|---:|---|
| `ss2-recomp-build17.apk` | 42,584,419 B | `f781d10a25cb7b5e21fde70c1b509baf00b3b3530e21b101697316f35593a029` |
| `All_PC_Demo.gro` | 338,177,744 B | `6f87531dfb96e563180121518232969dcc67cfd97d1a1a58aae5bbd75f51a073` |
| `Content_PC_DEMO_FRA.gro` | 18,025,031 B | `ee588caef350ff86f5d274b488439a67cb55ce2de36eed11cbf553d74785d9e3` |
| `Content_DEU.gro` | 205,576 B | `64aa357baed78d34b0042a36f035896ba0a0766ffdba1c41ca6bf1334dd8f09a` |
| `Content_ITL.gro` | 194,990 B | `2a4aec31801f05a804866d095f3dc20f2e18c74e09e5987b5383fee4fe886398` |
| `store-1.apk` | 2,934,955 B | `054727189a771e216087030bfda0991a9077a2c7f0532a0afd4e441d89d1887d` |
| `alien-arena-recomp-build6.apk` | 950,572,530 B | `1fe77134b3126cd291dd5e061f98efcbca29cdb720df94d08fc86a1146ad1cd9` |
| `far-cry-5.apk` | 33,993,498 B | `6978b45b8794b5ef096902526183f27802e12f7f33c8276f6e8182ad25e4a426` |
| `project-digimon-v1.17-android-build6.apk` | 54,728,142 B | `131fe31abaed52e039daa71c3641d4f2d1a888d72628746d96113126ab6b1c7d` |
| `tmnt2-recomp-build4.apk` | 13,447,870 B | `eafb403e1f1b69e14d8ffcf827ca7063b34f141b1c9eea5ba32964a3a801258f` |
| `tmnt2-gamedata.zip` | 1,712,512,429 B | `1f9f2cd2603153b52e809012068fc220b237c0073c8f978d3ae68419bdde6c20` |

Requirements: ARM64 Android 10+ (arm64-v8a), sideloaded debug-signed APKs. The Digimon build is `armeabi-v7a` (Android 7+, 32-bit app support).

## Credits and licences

- **Serious Sam II** © Croteam / 2K Games. October 2005 Demo 2 was published as a free public demo. Fan recompilation; not affiliated with or endorsed by Croteam or 2K Games.
- **Alien Arena 7.71.3**: engine GPL-2.0-or-later; game data © COR Entertainment, LLC, redistributed as a whole under the `alien-arena-data` licence for use with Alien Arena. Includes data and fonts from Debian packages `alien-arena`, `alien-arena-data`, `fonts-freefont-ttf`, and `fonts-aenigma`. Fan recompilation; not affiliated with or endorsed by COR Entertainment.
- **The Colonists 1.9.25**: belongs to its developer and publisher. It is a paid game, so the Android build is not offered for download. Unofficial fan port, not affiliated with or endorsed by them.
- **Far Cry (2004)**: developed by Crytek, published by Ubisoft; belongs to its rights holders. This unofficial fan port publishes the Android app for free; the game files are downloaded with the player's own GOG account, so the game still has to be bought. Not affiliated with or endorsed by them.
- **TMNT 2: Battle Nexus**: published by Konami; Teenage Mutant Ninja Turtles belongs to its rights holders. This unofficial fan port publishes the Android build and game data for free; not affiliated with or endorsed by them. Rights holders can ask for removal through the issues page.
- **Project Digimon Rumble Arena Remake v1.17**: fan-made PC game by Draco74. Digimon and Digimon Rumble Arena belong to their rights holders, including Bandai. Unofficial build, not affiliated with or endorsed by any of them.
- Rights holders: please open an issue if you want a build removed or a credit corrected.
