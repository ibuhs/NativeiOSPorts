<div align="center">

# Native iOS Ports

**Xbox 360 games recompiled to native ARM64 and running on an iPhone.**

![Platform](https://img.shields.io/badge/platform-iOS-black)
![CPU](https://img.shields.io/badge/CPU-native%20ARM64-blue)
![Method](https://img.shields.io/badge/method-static%20recompilation-purple)
![Games](https://img.shields.io/badge/games-103-brightgreen)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-support%20my%20work-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/ibuhs)

</div>

This is the index of my static recompilation projects. Each game's PowerPC code is translated to C++ ahead of time with [ReXGlue](https://github.com/rexglue/rexglue-sdk) and compiled for the phone, so no CPU is emulated at run time. Every project has its own repository with the build recipe, app shell, runtime patches and technical notes.

None of the repositories contain game code or assets. Each one needs your own disc image and your own iOS signing.

## All in one app

[**Xenith**](https://github.com/ibuhs/Xenith) puts 90 of these games in one app: a library with full-screen art where you import your own discs, switch between games without leaving the app, and keep saves, storage and play time in one place. It plays Nintendo Switch and Switch 2 games you build from your own files as well, with [NX 18 inside Xenith](https://github.com/ibuhs/Xenith/blob/main/switch/nx18/README.md). Contributions are welcome.

## Games

| Project | Game | Frame rate on an iPhone Duo | Graphics path | State |
| --- | --- | --- | --- | --- |
| [**RivalsiOS**](https://github.com/ibuhs/RivalsiOS) | Need for Speed Rivals | About 30 FPS, the game's cap | Direct Metal | Open world playable |
| [**MVC3**](https://github.com/ibuhs/MVC3) | Marvel vs. Capcom 3: Fate of Two Worlds | 60 FPS in matches | Vulkan on Metal | Matches playable |
| [**CryiOS**](https://github.com/ibuhs/CryiOS) | Crysis 3 | Stable 30 FPS, the game's cap | Direct Metal | Campaign playable |
| [**cry2iOS**](https://github.com/ibuhs/cry2iOS) | Crysis 2 | 31 FPS, the game's cap | Direct Metal | Boots into the campaign |
| [**Fifa19iOS**](https://github.com/ibuhs/Fifa19iOS) | FIFA 19 Legacy Edition | 60 FPS outside loading | Direct Metal | Boots to the menus and pitch |
| [**Horizon2iOS**](https://github.com/ibuhs/Horizon2iOS) | Forza Horizon 2 | 30 FPS, the game's cap | Direct Metal | Open world playable |
| [**CODMW3iOS**](https://github.com/ibuhs/CODMW3iOS) | Call of Duty: Modern Warfare 3 | 60 FPS, the game's cap, in menus and most mission windows | Direct Metal | Campaign playable; multiplayer not available |
| [**APF2K8iOS**](https://github.com/ibuhs/APF2K8iOS) | All-Pro Football 2K8 | 60 FPS on the title screen; 40–55 FPS in the attract-mode demo game | Direct Metal | Games mostly playable, with hiccups |
| [**POPTFSiOS**](https://github.com/ibuhs/POPTFSiOS) | Prince of Persia: The Forgotten Sands | 30 FPS, the game's cap, outside shader compiles | Direct Metal | Boots into the opening level |
| [**FSTREETiOS**](https://github.com/ibuhs/FSTREETiOS) | FIFA Street (2012) | 60 FPS, the game's cap, in matches | Direct Metal | 5-a-side matches playable |
| [**TKNiOS**](https://github.com/ibuhs/TKNiOS) | Tekken 6 | 60 FPS, the game's cap, in 29 of 47 windows; 55–59 FPS in the rest | Direct Metal | Fights playable; shaders built before the game starts |
| [**FStreet3iOS**](https://github.com/ibuhs/FStreet3iOS) | FIFA Street 3 | 56–60 FPS in matches, outside shader compiles | Direct Metal | Matches playable |
| [**Battle4iOS**](https://github.com/ibuhs/Battle4iOS) | Battlefield 4 | 30 FPS, the game's cap, in menus; 24–30 FPS in the campaign | Direct Metal | Campaign's first mission playable; multiplayer not available |
| [**Fallout3iOS**](https://github.com/ibuhs/Fallout3iOS) | Fallout 3 | 30 FPS, the game's cap, outside shader compiles | Direct Metal | Vault 101 childhood playable, to the 10th birthday |
| [**Battle3iOS**](https://github.com/ibuhs/Battle3iOS) | Battlefield 3 | 27.5–30 FPS in the campaign, mean 29.6, against the game's 30 FPS cap | Direct Metal | Campaign's first mission playable; multiplayer not available |
| [**MKombatiOS**](https://github.com/ibuhs/MKombatiOS) | Mortal Kombat Komplete Edition | 60 FPS, the game's cap, in the menus and 11 of 19 match windows; 31–59 FPS in the rest | Direct Metal | Arcade Ladder matches playable; shaders built before the game starts |
| [**BatmanACiOS**](https://github.com/ibuhs/BatmanACiOS) | Batman: Arkham City Game of the Year Edition | 30 FPS, the game's cap, in 22 of 27 windows of a Catwoman episode; 28.8–29.8 FPS in the rest | Direct Metal | Catwoman episode playable; Disc 2 add-ons installed by the app; shaders built before the game starts |
| [**NFSRuniOS**](https://github.com/ibuhs/NFSRuniOS) | Need for Speed: The Run | 28.5–30 FPS in the opening stage, mean 29.7, against the game's 30 FPS cap | Direct Metal | Story mode's opening stage playable; shaders built before the game starts |
| [**NFSMWiOS**](https://github.com/ibuhs/NFSMWiOS) | Need for Speed: Most Wanted (2005) | 60 FPS, the game's cap, in the menus and 32 of 38 race windows; 57.7–59.2 FPS in the rest | Direct Metal | Races playable; shaders built before the game starts |
| [**Left4Dead2iOS**](https://github.com/ibuhs/Left4Dead2iOS) | Left 4 Dead 2 | 29.5–30 FPS against the game's 30 FPS cap in the menus and 17 of 18 gameplay windows; 28 FPS in the other | Direct Metal | Single Player campaign playable; shaders built before the game starts |
| [**WWE2K17iOS**](https://github.com/ibuhs/WWE2K17iOS) | WWE 2K17 | 60 FPS, the game's cap, in the menus and 38 of 42 match windows; 58.9–59.6 FPS in the rest | Direct Metal | One on One matches playable; shaders built before the game starts |
| [**Prototype2iOS**](https://github.com/ibuhs/Prototype2iOS) | Prototype 2 | Mean 29.6 FPS outside movies in a 9-minute session, against the game's 30 FPS cap | Direct Metal | Start of the story playable; shaders built before the game starts |
| [**CODGhostsiOS**](https://github.com/ibuhs/CODGhostsiOS) | Call of Duty: Ghosts | Mean 59.6 FPS over the first 22 minutes of play against the game's 60 FPS cap; 34–60 FPS in scenes whose shaders were being built | Direct Metal | Campaign's opening mission playable; multiplayer not available; shaders built before the game starts |
| [**CODBlackOPSIIiOS**](https://github.com/ibuhs/CODBlackOPSIIiOS) | Call of Duty: Black Ops II | Mean 54.9 FPS over the first 6 minutes of the first mission against the game's 60 FPS cap; 44–60 FPS in its battle | Direct Metal | Campaign's first mission playable; Zombies and offline Multiplayer play on macOS, not yet tried on the phone; shaders built before the game starts |
| [**MEffect3iOS**](https://github.com/ibuhs/MEffect3iOS) | Mass Effect 3 | 30 FPS, the game's cap, in 43 of 53 windows of the Prologue, mean 29.7 | Direct Metal | Prologue playable; both discs, changed by the app; shaders built before the game starts |
| [**GTAIViOS**](https://github.com/ibuhs/GTAIViOS) | Grand Theft Auto IV | 30 FPS, the rate the game asks for, in 21 of 22 windows; 29.7 FPS in the other | Direct Metal | Opening playable to the first save; shaders built before the game starts |
| [**MPayne3iOS**](https://github.com/ibuhs/MPayne3iOS) | Max Payne 3 | 33 FPS, unevenly paced, in the session measured; the app now paces the game at an even 30 FPS, measured on a Mac | Direct Metal | Chapter 1 playable; both discs, changed by the app; shaders built before the game starts |
| [**BadCompanyiOS**](https://github.com/ibuhs/BadCompanyiOS) | Battlefield: Bad Company | 30 FPS, the game's cap, in 66 of 78 windows of the first mission, mean 29.8 | Direct Metal | First mission playable; the whole campaign's shaders generated from the disc and built before the game starts |
| [**BadCompany2iOS**](https://github.com/ibuhs/BadCompany2iOS) | Battlefield: Bad Company 2 | Mean 29.8 FPS in the first mission against the game's 30 FPS cap | Direct Metal | First mission playable; multiplayer not available; shaders built before the game starts |
| [**BattlefieldHardlineiOS**](https://github.com/ibuhs/BattlefieldHardlineiOS) | Battlefield Hardline | 28–29 FPS in the Prologue, mean 28.2, against the game's 30 FPS cap | Direct Metal | Prologue playable; multiplayer not available; shaders built before the game starts |
| [**InjusticeiOS**](https://github.com/ibuhs/InjusticeiOS) | Injustice: Gods Among Us Ultimate Edition | Measured on a Mac only: 60 FPS in most fight windows | Direct Metal | Fights playable on a Mac |
| [**HPHBPiOS**](https://github.com/ibuhs/HPHBPiOS) | Harry Potter and the Half-Blood Prince | 30 FPS, the game's cap, in all 20 gameplay windows; 60 FPS in movies | Direct Metal | Opening of the story playable; shaders built before the game starts |
| [**HPDH1iOS**](https://github.com/ibuhs/HPDH1iOS) | Harry Potter and the Deathly Hallows Part 1 | 30 FPS, the game's cap, in movies; mean 29.6 in the opening of the story, level loads included | Direct Metal | Start of the story playable; every mission loads on a Mac; shaders built before the game starts |
| [**HPDH2iOS**](https://github.com/ibuhs/HPDH2iOS) | Harry Potter and the Deathly Hallows: Part 2 | 30 FPS, the game's cap, in 44 of 45 windows of a 7.5-minute session, the first minute of play included | Direct Metal | Start of the story playable; every level loads on a Mac; shaders built before the game starts |
| [**HPOPiOS**](https://github.com/ibuhs/HPOPiOS) | Harry Potter and the Order of the Phoenix | 30 FPS, the game's cap, in the first 3 minutes of a new adventure; 60 FPS in movies | Direct Metal | Start of the story playable; shaders built before the game starts |
| [**KongiOS**](https://github.com/ibuhs/KongiOS) | Peter Jackson's King Kong | Mean 29.7 FPS in the opening chapters against the game's 30 FPS cap | Direct Metal | Opening chapters playable; shaders built before the game starts |
| [**Skate3iOS**](https://github.com/ibuhs/Skate3iOS) | Skate 3 | 60 FPS, the game's cap, while skating | Direct Metal | Career and free skating playable; online features not available; shaders built before the game starts |
| [**FightNight3iOS**](https://github.com/ibuhs/FightNight3iOS) | Fight Night Round 3 | 30 FPS, the game's cap, in all 17 gameplay windows | Direct Metal | Fights playable; career and training played on a Mac; shaders built before the game starts |
| [**WolfensteiniOS**](https://github.com/ibuhs/WolfensteiniOS) | Wolfenstein (2009) | 30 FPS, the game's cap, in 91 of 92 windows of the opening mission; 29.8 FPS in the other | Direct Metal | Opening mission playable from start to finish; every campaign map loads on a Mac; multiplayer not available; shaders built before the game starts |
| [**NCA14iOS**](https://github.com/ibuhs/NCA14iOS) | NCAA Football 14 | 60 FPS during plays, 30 FPS in replays and close-ups, the game's own rates | Direct Metal | Matches playable; Road to Glory and offline Dynasty opened on a Mac; online features not available; shaders built before the game starts |
| [**SleepingDogsiOS**](https://github.com/ibuhs/SleepingDogsiOS) | Sleeping Dogs | 30 FPS, the game's cap, in 95 of 96 windows of a 16-minute session | Direct Metal | Start of the story playable, on to the night market on a Mac; online features not available; shaders built before the game starts |
| [**MarvelUltimateiOS**](https://github.com/ibuhs/MarvelUltimateiOS) | Marvel: Ultimate Alliance (Gold Edition) | 30 FPS in the first minute of the story; up to 60 FPS in menus and movies | Direct Metal | Start of the story playable; every zone and comic mission loads on a Mac; online features not available; shaders built before the game starts |
| [**SpecOpsiOS**](https://github.com/ibuhs/SpecOpsiOS) | Spec Ops: The Line | 30 FPS, the game's cap, in the prologue and first chapter (mean 30.0) | Direct Metal | Start of the campaign playable; every campaign map opened on a Mac; online features not available; shaders built before the game starts |
| [**SpidermanSDiOS**](https://github.com/ibuhs/SpidermanSDiOS) | Spider-Man: Shattered Dimensions | 30 FPS, the game's cap, in 27 of 32 windows of the opening, mean 29.8 | Direct Metal | Opening playable; parts of the first four levels run on a Mac; online features not available; shaders built before the game starts |
| [**SpidermanWOSiOS**](https://github.com/ibuhs/SpidermanWOSiOS) | Spider-Man: Web of Shadows | 30 FPS, the game's cap, mean 29.9 on a Mac; not played on an iPhone | Direct Metal | New game, the prelude and a loaded save; 46 missions from every act opened and played by script on a Mac; shaders built before the game starts |
| [**SpidermanEOTiOS**](https://github.com/ibuhs/SpidermanEOTiOS) | Spider-Man: Edge of Time | 30 FPS, the game's cap; mean 29.8 in two short sessions | Direct Metal | Played from the start on an iPhone Duo; 73 of its 158 checkpoints opened and played by script on a Mac; cheats and checkpoint skip; shaders built before the game starts |
| [**SpidermanFOFiOS**](https://github.com/ibuhs/SpidermanFOFiOS) | Spider-Man: Friend or Foe | Up to 60 FPS, mean 58.9 on a Mac; not played on an iPhone | Direct Metal | New game and a loaded save; 101 of its 103 areas opened and played by script on a Mac; shaders built before the game starts |
| [**WolverineiOS**](https://github.com/ibuhs/WolverineiOS) | X-Men Origins: Wolverine – Uncaged Edition | 30 FPS, the game's cap, in 30 of 35 windows of the opening, mean 29.8 | Direct Metal | Start of the story playable; every checkpoint loads on a Mac; shaders built before the game starts |
| [**Spiderman3iOS**](https://github.com/ibuhs/Spiderman3iOS) | Spider-Man 3 | 30 FPS, the game's cap, in 71 of 91 windows of a 15-minute session, mean 29.9 | Direct Metal | Story and open city playable; every story mission starts on a Mac; shaders built before the game starts |
| [**GTAViOS**](https://github.com/ibuhs/GTAViOS) | Grand Theft Auto V | Mean 29.9 FPS against the game's 30 FPS cap in the first 9.5 minutes of play; mean 28.7 once the phone was hot | Direct Metal | Start of the story and the open world playable; both discs; Online not available; shaders built before the game starts |
| [**AmazingSpidermaniOS**](https://github.com/ibuhs/AmazingSpidermaniOS) | The Amazing Spider-Man | Mean 29.6 FPS against the game's 30 FPS cap in 24 minutes of the story | Direct Metal | Start of the story playable; 56 missions from all 13 chapters opened on a Mac; shaders built before the game starts |
| [**AmazingSpiderman2iOS**](https://github.com/ibuhs/AmazingSpiderman2iOS) | The Amazing Spider-Man 2 | 30 FPS, the game's cap, in 34 of 43 windows of 7 minutes of the story, mean 29.9 | Direct Metal | Start of the story playable; 55 of the story list's 59 entries opened on a Mac; shaders built before the game starts |
| [**LanterniOS**](https://github.com/ibuhs/LanterniOS) | Green Lantern: Rise of the Manhunters | 30 FPS, the game's cap, in all 22 windows of 3.7 minutes of play | Direct Metal | Start of the story playable; all ten levels run on a Mac; shaders built before the game starts |
| [**AssassinsCreed2iOS**](https://github.com/ibuhs/AssassinsCreed2iOS) | Assassin's Creed II | 30 FPS at the title after resume in an 81-second test, heat 2 | Direct Metal | Abstergo checkpoint reloaded on Mac |
| [**AssassinsCreedBrotherhoodiOS**](https://github.com/ibuhs/AssassinsCreedBrotherhoodiOS) | Assassin's Creed Brotherhood | 29.7–30.0 FPS during startup and recap after resume in an 84-second test, heat 2 | Direct Metal | Mass Exodus save reloaded on Mac |
| [**AssassinCreedRevelationsiOS**](https://github.com/ibuhs/AssassinCreedRevelationsiOS) | Assassin's Creed Revelations | 29.9–30.0 FPS in four minutes on Animus Island, build 2 | Direct Metal | Story Mode opening on Duo, Sequence 1 in Masyaf on Mac |
| [**AssassinsCreed3iOS**](https://github.com/ibuhs/AssassinsCreed3iOS) | Assassin's Creed III | 59.9–60.1 FPS in 90 of 96 windows in the opening jungle on a Mac | Direct Metal | Opening of the campaign on a Mac; Disc 1 only; multiplayer not available; shaders built before the game starts |
| [**CaptainAmericaiOS**](https://github.com/ibuhs/CaptainAmericaiOS) | Captain America: Super Soldier | 59.8–60.1 FPS in 86 of 91 windows of 7.7 minutes on the phone, from the title into the prologue | Direct Metal | Prologue on the phone and on a Mac; shaders built before the game starts |
| [**CODAdvancedWarfareiOS**](https://github.com/ibuhs/CODAdvancedWarfareiOS) | Call of Duty: Advanced Warfare | 537 of 724 windows at 59.9 FPS or more over all 15 later campaign maps on a Mac | Direct Metal | Every campaign map opened and played for a few minutes on a Mac; install disc's packages installed by the app; Multiplayer and Exo Survival not available; shaders built before the game starts |
| [**DevilMayCry4iOS**](https://github.com/ibuhs/DevilMayCry4iOS) | Devil May Cry 4 | 59.5 FPS or more in 178 of 194 windows of a 17-minute session on a Mac | Direct Metal | Opening, saving and loading on a Mac; all 20 missions and Bloody Palace opened and played for about 25 seconds per room; shaders built before the game starts |
| [**XMenOfficialGameiOS**](https://github.com/ibuhs/XMenOfficialGameiOS) | X-Men: The Official Game | 59.5 FPS or more in 40 of 44 windows of a 4-minute first launch | Direct Metal | Opening and a new profile on the phone; every level opened and played for two and a half minutes on a Mac; shaders built before the game starts |
| [**SplinterCellBlacklistiOS**](https://github.com/ibuhs/SplinterCellBlacklistiOS) | Splinter Cell: Blacklist | 30 FPS, the game's cap, in 13 of 19 gameplay windows of a 7-minute first launch, mean 29.3 | Direct Metal | Opening mission on the phone, with both discs; every campaign mission opened and played for short stretches on a Mac; shaders built before the game starts |
| [**LOTRConquestiOS**](https://github.com/ibuhs/LOTRConquestiOS) | The Lord of the Rings: Conquest | 30 FPS, the game's cap, in 7 of 9 windows of a 2-minute first launch, the others at 29.6 and 29.8 | Direct Metal | A short session on the phone; every campaign mission and Instant Action map opened and played for about two minutes on a Mac; shaders built before the game starts |
| [**BattleForMiddleEarth2iOS**](https://github.com/ibuhs/BattleForMiddleEarth2iOS) | The Lord of the Rings: The Battle for Middle-earth II | 30 FPS, the game's cap, at the start of the first mission, in a first launch of under two minutes | Direct Metal | Start of the campaign on the phone; all 16 missions and 17 skirmish maps opened on a Mac; shaders built before the game starts |
| [**WatchDogsiOS**](https://github.com/ibuhs/WatchDogsiOS) | Watch Dogs | 30 FPS, the game's cap, in 45 of 48 windows of the last eight minutes of a 14-minute first launch, mean 29.96 | Direct Metal | The first 14 minutes of the story on the phone; most missions of Acts 1 and 2 opened and played for short stretches on a Mac; built-in cheats; shaders built before the game starts |
| [**NarutoStorm2iOS**](https://github.com/ibuhs/NarutoStorm2iOS) | Naruto Shippuden: Ultimate Ninja Storm 2 | 30 FPS, the game's cap, in the last 16 of 27 windows of a 4.5-minute session, mean 29.9 over all of it | Direct Metal | 4.5 minutes on the phone; village, Free Battle, five story battles and all nine boss battles opened on a Mac; shaders built before the game starts |
| [**NarutoStorm3iOS**](https://github.com/ibuhs/NarutoStorm3iOS) | Naruto Shippuden: Ultimate Ninja Storm 3 Full Burst | 30 FPS, the game's cap: 29.9 FPS or more in 15 of 22 windows of a 4-minute first launch, mean 29.8 | Direct Metal | Running on the phone; the story's prologue, two of its battles in part and free battles on 13 of 40 stages on a Mac, with one crash there not diagnosed; shaders built before the game starts |
| [**WarInTheNorthiOS**](https://github.com/ibuhs/WarInTheNorthiOS) | The Lord of the Rings: War in the North | 30 FPS, the game's cap, between shader builds; 15.7–27.5 FPS while many new shaders are built | Direct Metal | Start of the story in Bree on the phone; all 26 story levels opened on a Mac; shaders built before the game starts |
| [**LastRemnantiOS**](https://github.com/ibuhs/LastRemnantiOS) | The Last Remnant | 30 FPS, the game's cap, in 16 of 19 windows of the title and the opening film, the others at 29.0–29.9 | Direct Metal | A 4-minute session up to the first battle on the phone; over 100 places, monster fights and a story battle on a Mac, with one battle crash not diagnosed; both discs, changed by the app; shaders built before the game starts |
| [**IncredibleHulkiOS**](https://github.com/ibuhs/IncredibleHulkiOS) | The Incredible Hulk | 30 FPS, the game's cap: mean 29.98 over the last five minutes of a 7-minute first session | Direct Metal | One phone session without a crash; the first mission, open-world Manhattan and all 80 missions opened and played for about a minute each on a Mac, with one crash there not diagnosed; shaders built before the game starts |
| [**Payday2iOS**](https://github.com/ibuhs/Payday2iOS) | PAYDAY 2 | 60 FPS, the cap the player chooses in Settings (or 30): 59.9 FPS or more in 26 of 30 windows of the safe house on a hot phone, mean 59.9 | Direct Metal | Running on the phone, where the safe house has been played; every heist on the disc visited by a script on a Mac for about 70 seconds without a crash, and progress loaded after a relaunch; Crime.net Offline only; shaders built before the game starts |
| [**PiratesAtWorldsEndiOS**](https://github.com/ibuhs/PiratesAtWorldsEndiOS) | Pirates of the Caribbean: At World's End | 30 FPS, the game's cap, in 23 of 27 windows of a 5-minute first launch, mean 29.97 | Direct Metal | A new game started and played on the phone; 34 worlds opened and played by script on a Mac; shaders built before the game starts |
| [**EvilWithiniOS**](https://github.com/ibuhs/EvilWithiniOS) | The Evil Within | 28.0 to 29.9 FPS in a first session of 100 seconds on the phone (cap 30) | Direct Metal | Scenery flickered in that session, its cause fixed in version 2 and checked on a Mac; title, menus, the opening, a continued save and 13 chapters opened and moved through by a script on a Mac, with one crash a few seconds after the title, its likely cause fixed; shaders built before the game starts |
| [**PrinceCaspianiOS**](https://github.com/ibuhs/PrinceCaspianiOS) | The Chronicles of Narnia: Prince Caspian | 30 FPS, the game's cap, in the first level set, with no frame over 37 ms | Direct Metal | Opening, menus and the start of a new game on the phone in a 2.5-minute first launch; all 42 missions opened and played by script on a Mac without a crash; shaders built before the game starts |
| [**TerminatorSalvationiOS**](https://github.com/ibuhs/TerminatorSalvationiOS) | Terminator Salvation | Mean 55.9 FPS (at most 60) over three and a half minutes of a first launch, on a warm phone | Direct Metal | The first minutes on the phone; all 18 levels opened at 51 checkpoints and played by a script on a Mac; shaders built before the game starts |
| [**IronMan2iOS**](https://github.com/ibuhs/IronMan2iOS) | Iron Man 2 | 30 FPS, the game's cap, in 59 of 61 windows of ten minutes of play | Direct Metal | First mission and the start of the second on the phone; all eleven mission levels run on a Mac; shaders built before the game starts |
| [**ironManiOS**](https://github.com/ibuhs/ironManiOS) | Iron Man | Mean 59.6 FPS against the game's 60 FPS cap in the first 11 minutes of play | Direct Metal | Start of the story playable, through the desert mission; all 13 missions run on a Mac; shaders built before the game starts |
| [**SaintsRow3iOS**](https://github.com/ibuhs/SaintsRow3iOS) | Saints Row: The Third | 29.7–30.1 FPS once loaded, at the 30 FPS setting (or up to 60, chosen in Settings); one 2.5-minute session, heat level 2, GPU up to 89% busy | Direct Metal | One short first session on the phone, without a crash; played on a Mac by script: 32 missions, most at their later checkpoints too, the city by day and night, a save loaded after a relaunch, title update and add-ons from the second disc |
| [**SaintsRow4iOS**](https://github.com/ibuhs/SaintsRow4iOS) | Saints Row IV | 30 FPS held by the port (or the game's own uncapped setting, chosen in Settings): mean 30.0 over the last 3.5 minutes of a 6-minute first session, 28.1 before that | Direct Metal | One phone session without a crash; on a Mac every story mission was opened and played for a minute or two by a script, a save loaded after a relaunch, title update and eight add-ons from the second disc |
| [**MetalGearSolid5iOS**](https://github.com/ibuhs/MetalGearSolid5iOS) | Metal Gear Solid V: The Phantom Pain | Held at 30 FPS by the port, 60 in Settings; mean 23 to 27 FPS on a Mac that was running many other games | Direct Metal | Unfinished: New Game, the first half of the prologue, parts of Episode 1 and free roam on a Mac; not played on an iPhone yet; Metal Gear Online not supported |
| [**MetalGearSolidHDiOS**](https://github.com/ibuhs/MetalGearSolidHDiOS) | Metal Gear Solid HD Collection | Never run on an iPhone; 51 to 60 FPS in Metal Gear Solid 2 and up to 60 in Peace Walker on a Mac | Direct Metal | Unfinished and stopped: the iPhone app was never built. Metal Gear Solid 2, 3 and Peace Walker start and draw correctly in the parts looked at on a Mac |
| [**NFSMostWanted2012iOS**](https://github.com/ibuhs/NFSMostWanted2012iOS) | Need for Speed: Most Wanted (2012) | The game's 30 FPS cap: mean 29.9 on a cool phone, 29.3 over 15 minutes on a hot one | Direct Metal | Running on the phone: the opening and free driving in the city. No race has been finished in testing; shaders built before the game starts |
| [**HAWXiOS**](https://github.com/ibuhs/HAWXiOS) | Tom Clancy's H.A.W.X | 59.3–60.1 FPS in 20 of 24 measured windows on a quiet Mac, 47.7–55.3 in four with one long pause each; not played on an iPhone | Direct Metal | New campaign, the replay and debriefing after a mission, and a loaded save on a Mac; all 19 missions opened and flown by script; missions were ended by a test command, so the campaign's own step to the next one has not been seen; no online play; shaders built before the game starts |
| [**HAWX2iOS**](https://github.com/ibuhs/HAWX2iOS) | Tom Clancy's H.A.W.X 2 | 29.96 FPS on average on a quiet Mac, with a 30 FPS cap; not played on an iPhone | Direct Metal | The first mission from the runway to its first checkpoint and Continue Story on a Mac; all 20 story missions opened and flown by script; Uplay in the menu closes the app; no online play; shaders built before the game starts |
| [**Fable2iOS**](https://github.com/ibuhs/Fable2iOS) | Fable II | 29.4–30.0 FPS in play on a quiet Mac, with a 30 FPS cap; not played on an iPhone | Direct Metal | New game with its opening film, the first walk through Bowerstone Old Town and Continue on a Mac; 47 regions, caves, tombs and demon doors opened and played for about a minute and a half each, without a crash; no online co-op; shaders built before the game starts |
| [**Fable3iOS**](https://github.com/ibuhs/Fable3iOS) | Fable III | 29.4–30.0 FPS in play on a quiet Mac, with a 30 FPS cap; not played on an iPhone | Direct Metal | New game with its opening film, the walk out to the castle's terrace and Continue on a Mac; 43 regions, caves and demon doors opened and played for about two minutes each, without a crash; no online co-op; shaders built before the game starts |
| [**DarksidersiOS**](https://github.com/ibuhs/DarksidersiOS) | Darksiders | 59.4–60.0 FPS in play on a Mac outside long frames from first-use shaders and loading, or 30 as a setting; mean 55.2 FPS in a first session of 2.5 minutes on an iPhone Duo in Xenith, 42.3–56.4 in its last seven windows with new shaders | Direct Metal | New game on an iPhone Duo; films, saves and Continue on a Mac; 55 of the 227 regions opened and played for about 20 seconds each; one tunnel region ends the game when a test command opens it directly; shaders built before the game starts |
| [**Darksiders2iOS**](https://github.com/ibuhs/Darksiders2iOS) | Darksiders II | 59.6–60.0 FPS in the open world on a Mac outside long frames from first-use shaders and loading, or 30 as a setting; mean 59.4 FPS in a first session of 8.6 minutes on an iPhone Duo in Xenith | Direct Metal | New game and saves on an iPhone Duo; films and Continue on a Mac; 127 regions in seven worlds opened and played for about 20 seconds each; six of them ended the game when a test command opened them and opened normally on the next try; shaders built before the game starts |
| [**RaceDriverGRIDiOS**](https://github.com/ibuhs/RaceDriverGRIDiOS) | GRID | 30.0 FPS, the game's cap, in 8 of 9 measured windows of a race with 8 cars on a Mac; not played on an iPhone | Direct Metal | Races on 11 circuits and city tracks, one to its results, a saved profile, replay and flashback on a Mac; no online play; shaders built before the game starts |
| [**GRID2iOS**](https://github.com/ibuhs/GRID2iOS) | GRID 2 | 30.0 FPS, the game's cap, in 12 of 12 measured windows of a night race with 12 cars on a Mac; not played on an iPhone | Direct Metal | The first career races, custom events by day and night, a saved career, replay and flashback on a Mac; add-on cars stay locked; no online play; shaders built before the game starts |
| [**GRIDAutosportiOS**](https://github.com/ibuhs/GRIDAutosportiOS) | GRID Autosport | 30.0 FPS, the game's cap, in 12 of 12 measured windows of a race with 16 cars on a Mac; not played on an iPhone | Direct Metal | A career race with 16 cars, custom events in six classes, a saved career and flashback on a Mac; no online play; shaders built before the game starts |
| [**DishonorediOS**](https://github.com/ibuhs/DishonorediOS) | Dishonored | 29.8 FPS on average in the first city level on a Mac, with a 30 FPS cap; not played on an iPhone | Direct Metal | New game to Dunwall Tower, autosave and Continue on a Mac; 68 maps of the game and its add-ons opened and played for about 40 seconds each in one session, without a crash; needs the title update from the second disc; no English voices on the European disc; shaders built before the game starts |
| [**UltraStreetFighter4iOS**](https://github.com/ibuhs/UltraStreetFighter4iOS) | Ultra Street Fighter IV | 60 FPS in fights on a Mac: a mean of 16.67 to 16.75 ms per picture; not played on an iPhone | Direct Metal | Arcade, trials, two players and saves on a Mac; all 44 characters fought and all 28 stages loaded in 46 matches of the computer against itself, without a crash; no online play; shaders built before the game starts |
| [**DeusExHumanRevolutioniOS**](https://github.com/ibuhs/DeusExHumanRevolutioniOS) | Deus Ex: Human Revolution | 30 FPS, the game's cap, in a Detroit street on a Mac; not played on an iPhone | Direct Metal | New game, saves and both disc changes on a Mac; 56 areas of the story and The Missing Link opened and played for about 25 seconds each, without a crash; shaders built before the game starts |
| [**GhostReconFutureSoldieriOS**](https://github.com/ibuhs/GhostReconFutureSoldieriOS) | Ghost Recon: Future Soldier | 29.7–30.0 FPS on a Mac, the game's cap being 30; not played on an iPhone | Direct Metal | New campaign, saves and checkpoints on a Mac; all 13 missions opened and played by a script for a few minutes each, and the first Guerrilla wave; no online play; shaders built before the game starts |
| [**HaloReachiOS**](https://github.com/ibuhs/HaloReachiOS) | Halo: Reach | Mean 28.4 FPS after the menus in a 3.5-minute first session on a hot phone; the campaign's rate is 30 | Direct Metal | Unfinished: the first mission on the phone; on a Mac a new game, saves, Firefight and a custom game; the picture breaks up in three later missions; no online play |
| [**Halo4iOS**](https://github.com/ibuhs/Halo4iOS) | Halo 4 | About 30 FPS, the campaign's rate, on a Mac; not played on an iPhone | Direct Metal | Unfinished: all 77 start points of the campaign opened and played by script on a Mac; opening Infinity sometimes crashes; no online play |
| [**NarutoStormRevolutioniOS**](https://github.com/ibuhs/NarutoStormRevolutioniOS) | Naruto Shippuden: Ultimate Ninja Storm Revolution | 30 FPS, the game's cap, in 15 of 19 windows of a first session on a warm phone (mean 29.8, lowest 28.7) | Direct Metal | Free Battle on all 39 stages, Ninja World Tournament's island; Online Battle not available; shaders built before the game starts |
| [**LegoHarryPotter14iOS**](https://github.com/ibuhs/LegoHarryPotter14iOS) | LEGO Harry Potter: Years 1-4 | 60 FPS, the game's cap, in 105 of 119 windows of a 10-minute first session on a warm phone (mean 59.7, lowest 54.0) | Direct Metal | One phone session without a crash; on a Mac a new game and its first levels, and 184 levels, hubs and cutscene sets from all four school years opened by script; shaders built before the game starts |
| [**LegoHarryPotter57iOS**](https://github.com/ibuhs/LegoHarryPotter57iOS) | LEGO Harry Potter: Years 5-7 | 30 FPS, the game's cap, in 92 of 105 windows of a 17-minute first session on a warm phone (mean 29.9, lowest 28.5) | Direct Metal | One phone session without a crash, with flicker in the flight over London; on a Mac a new game and its first playable level, and 102 levels, hubs and cutscene sets from all four parts of the story opened and played by script; shaders built before the game starts |

### [RivalsiOS](https://github.com/ibuhs/RivalsiOS)

Need for Speed Rivals, built from four executables that the runtime loads as native modules. It is the first of these ports to render straight to Metal, using the [XeniOS](https://github.com/xenios-jp/XeniOS) renderer packaged as a ReXGlue graphics driver. That change took gameplay from 6–16 FPS under Vulkan to about 30 FPS.

### [MVC3](https://github.com/ibuhs/MVC3)

Marvel vs. Capcom 3 at a full 60 FPS in matches. The game needed no title-specific fixes to boot; the one runtime change made for it removes shader compilation stutter and applies to any game.

### [CryiOS](https://github.com/ibuhs/CryiOS)

Crysis 3, with the campaign loading and playable. With the same direct Metal driver as RivalsiOS it holds 30 FPS even on a hot phone, where the Vulkan path fell to 14–26 FPS. The notes cover the HDR lighting fix, the work that halved CPU use, and where the remaining GPU time goes.

### [cry2iOS](https://github.com/ibuhs/cry2iOS)

Crysis 2, booting through the menus into the campaign's opening on the same direct Metal driver. On the phone it held 31 FPS after the level load with the GPU 32–65% busy. The only title-specific change is mapping the engine's Lua error jumps, located by matching them against the Crysis 3 port.

### [Fifa19iOS](https://github.com/ibuhs/Fifa19iOS)

FIFA 19 Legacy Edition at 60 FPS on a hot phone, apart from loading. The game is built from four executables: the main one and three DLLs it loads from the disc after start, each translated separately and loaded as a native library.

### [Horizon2iOS](https://github.com/ibuhs/Horizon2iOS)

Forza Horizon 2, driving the open world at its 30 FPS cap once the first shaders are built. It is three executables translated separately, with recompiler overrides and a racing touch overlay carried over from [FH2 Recompiled](https://github.com/Gabrick75/fh2-recompiled): a steering stick under the left thumb, gas and brake pedals under the right.

### [CODMW3iOS](https://github.com/ibuhs/CODMW3iOS)

Call of Duty: Modern Warfare 3's campaign, from a new game into the first missions. Menus and most mission windows hold the game's 60 FPS cap; some mission stretches fell to 37–58 FPS on a hot phone. The script interpreter needed its error jumps mapped, and the iOS audio driver was changed to stop menu crackle. Multiplayer is a separate executable the runtime cannot switch to yet.

### [APF2K8iOS](https://github.com/ibuhs/APF2K8iOS)

All-Pro Football 2K8, mostly playable on the phone, with hiccups. In the attract-mode demo game it ran at 40–55 FPS with the GPU about half busy; the title screen holds 60 FPS. The code generator read 23 of the game's jump tables short, so the port declares their full contents. The game's large heap needed the runtime's title memory cap removed. Score bar text and player shadows flickered until the Metal driver was set to copy guest memory at submission instead of letting the GPU read it directly.

### [POPTFSiOS](https://github.com/ibuhs/POPTFSiOS)

Prince of Persia: The Forgotten Sands, from the menus into the opening level at the game's 30 FPS cap on a hot phone, apart from new shaders compiling. One function's tail, placed after the next function, had to be declared to the code generator. Scenery flickered on the phone because the renderer answered the game's occlusion queries with guesses; the app now has it wait for the GPU's real counts.

### [FSTREETiOS](https://github.com/ibuhs/FSTREETiOS)

FIFA Street (2012), from the menus into 5-a-side matches at the game's 60 FPS cap on a hot phone. The game itself lives in a DLL that a small launcher loads, so the launcher's function table had to move out of the DLL's way, and two code blocks the compiler shared between functions were declared to the code generator. The crowd drew as magenta figures in a match whose shaders were not yet built, because the renderer drew it through a colourless stand-in; the app now compiles each shader when it is first needed.

### [TKNiOS](https://github.com/ibuhs/TKNiOS)

Tekken 6, with Practice on all 16 stages, Arcade and the campaign's first level played on the Mac. On a hot phone it held the game's 60 FPS cap for most of a 4-minute session, the rest at 55–59 FPS. Every shader recorded on the Mac (all 16 stages and the campaign's first level) is built behind a progress screen before the game starts, which took 14 seconds on the phone. Three table dispatches that the code generator took for jump tables are replaced. The game wakes its waiting threads by pulsing events, which the runtime can miss, and froze three ways until those waits were made to check again or the signal made to stay set.

### [FStreet3iOS](https://github.com/ibuhs/FStreet3iOS)

FIFA Street 3, from the menus into a match on a hot phone. In about three and a half minutes of a match it ran at 56–60 FPS, with a mean of 58, outside shader compiles; the title screen holds 60 FPS. The game is a single executable and needed only its C runtime's `setjmp` and `longjmp` mapped.

### [Battle4iOS](https://github.com/ibuhs/Battle4iOS)

Battlefield 4's campaign, from the menus into its first mission, Baku. On a hot phone the mission ran at 24–30 FPS, with a mean of 28; the game's own threads keep more than four of the phone's six cores busy. The game is a launcher and three modules translated separately. Its job system needed a lock around free lists the recompiled code cannot update atomically, and the app installs the HD Content package from Disc 1 itself, through a runtime change that streams packages too large to map on iOS. Every shader recorded so far is built behind a progress screen at launch, and new ones are compiled before their first draw instead of being skipped.

### [Fallout3iOS](https://github.com/ibuhs/Fallout3iOS)

Fallout 3, from a new game through the Vault 101 childhood to the 10th birthday party. In a 19-minute first session on a hot phone it held the game's 30 FPS cap in 100 of 114 windows; the others were at 26.9–29.8 FPS, half of them while new shaders compiled. The game needed no title-specific code at all. The runtime answers the character-name prompt with the game's default name, because its keyboard dialog cannot be worked by touch.

### [Battle3iOS](https://github.com/ibuhs/Battle3iOS)

Battlefield 3's campaign, from the menus through its first mission, Semper Fidelis, to the load of the next. On a hot phone the mission ran at 27.5–30 FPS, with a mean of 29.6, against the game's 30 FPS cap. It is built like Battle4iOS: a launcher and three modules translated separately, the HD Content package from Disc 1 installed by the app, and stored shaders built at launch. Skipping the intro movie froze the game until the host's copies of the game's events were kept in step with the game's own writes to them, and starting the campaign asked for Disc 2 until the app answered that the disc is in the drive.

### [MKombatiOS](https://github.com/ibuhs/MKombatiOS)

Mortal Kombat Komplete Edition, from the menus into Arcade Ladder matches. On a hot phone the menus and 11 of 19 windows of a match held the game's 60 FPS cap. The game is a single executable; it needed its C runtime's error jumps mapped and its Xbox fiber routines replaced with the runtime's native ones, and nothing else. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch: 11 s on a clean install, 0.1 s afterwards.

### [BatmanACiOS](https://github.com/ibuhs/BatmanACiOS)

Batman: Arkham City Game of the Year Edition. On a warm phone a Catwoman episode held the game's 30 FPS cap in 22 of 27 windows and stayed at 28.8 FPS or above in the rest; on a Mac the story ran from a new game through the prologue to the first fight in the city. The game runs from Disc 1 and needed only its C runtime's error jumps mapped. The app installs the add-ons from Disc 2 at the first launch. The game found them only after a hook held its content call open until the runtime had mounted each package, because the runtime read the package's drive name from game memory that had been reused by then. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch: 12.8 s on the first launch.

### [NFSRuniOS](https://github.com/ibuhs/NFSRuniOS)

Need for Speed: The Run, from the menus into the opening stage of The Run. On a hot phone gameplay ran at 28.5–30 FPS, with a mean of 29.7, against the game's 30 FPS cap; on a Mac the story ran on to the race to Nob Hill in San Francisco at 30 FPS. It runs on the same Frostbite 2 engine as Battle3iOS and is built the same way, from a launcher and three modules translated separately, but needs no HD Content package or second disc. Skipping the intro movie froze the game for the same reason as in Battlefield 3, and the same event hooks fixed it. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch: 10.0 s on a clean install, 0.2 s afterwards.

### [NFSMWiOS](https://github.com/ibuhs/NFSMWiOS)

Need for Speed: Most Wanted (2005), from the menus into races. On a cool phone the menus and 32 of 38 windows of two races held the game's 60 FPS cap, and the rest stayed at 57.7 FPS or above; on a Mac the Career ran through its opening races. The game is a single executable. Besides its C runtime's error jumps, it needed two of its waiting loops to give up the CPU instead of spinning, and memory fences on its render command queue: the Xbox processor kept the queue's stores in order, the iPhone's does not, and the render thread read a command before it was written. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch: 1.2 s on a clean install, 0.1 s afterwards.

### [Left4Dead2iOS](https://github.com/ibuhs/Left4Dead2iOS)

Left 4 Dead 2, from the menus into the Single Player campaign. On the phone the menus and 17 of 18 gameplay windows held the game's 30 FPS cap, with a mean of 29.7 in gameplay; on a Mac the first map of each of the five campaigns loaded and ran at 29.5–30 FPS in most windows. The Source engine comes as a launcher and 21 DLLs, each translated separately and loaded as a native library. One DLL's function table had to move out of another's way, two engine start-up functions use a floating-point instruction the code generator cannot translate and were replaced, and the runtime's title memory cap was removed, because the game went over it while loading its second map. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch: 6.6 s on a clean install, 0.2 s afterwards.

### [WWE2K17iOS](https://github.com/ibuhs/WWE2K17iOS)

WWE 2K17, from the menus into One on One matches. On the phone the menus and 38 of 42 windows of a match held the game's 60 FPS cap, and the rest stayed at 58.9 FPS or above; on a Mac a Normal match at WrestleMania and a Hell in a Cell match, both with entrances, ran to the result screen. The game is a single executable. Besides its C runtime's error jumps, it needed one change: the graphics library's wait for the GPU spun a whole core, so it now gives up the CPU and then sleeps in short steps, which brought that thread from about 90% of a core to about 10% at the same frame rate. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch: 2.6 s on a clean install, 0.1 s afterwards.

### [Prototype2iOS](https://github.com/ibuhs/Prototype2iOS)

Prototype 2, from a new game into the start of the story. On a hot phone, a 9-minute session averaged 29.6 FPS outside movies against the game's 30 FPS cap; the game itself caps some scenes at 20 FPS. It is a single executable. It needed its error jumps and stack-switching fibers mapped to the runtime, the runtime's memory limit lifted, and the graphics library's wait for the GPU changed to sleep instead of spinning. Every recorded shader is built before the game starts, behind a progress screen.

### [CODBlackOPSIIiOS](https://github.com/ibuhs/CODBlackOPSIIiOS)

Call of Duty: Black Ops II, from the menus into the campaign's first mission. On the phone its opening averaged 59.3 FPS against the game's 60 FPS cap, and the battle after it 51.6. The game wakes its worker threads once for every job it queues, and the runtime slept briefly each time, which took more than half of the main thread; replacing that one event with a host condition variable removed the cost. The game writes a checkpoint to storage only on **Save and Quit**. Multiplayer and Zombies are a second executable, translated as a library of its own; the app switches between the two, and offline matches have been played on macOS. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch: 16.6 s on a clean install with the first store of 888 pipelines, 0.2 s afterwards.

### [CODGhostsiOS](https://github.com/ibuhs/CODGhostsiOS)

Call of Duty: Ghosts, from the menus into the campaign's opening mission, including its space station section. On the phone the first 22 minutes of play averaged 59.6 FPS against the game's 60 FPS cap; scenes played for the first time ran slower while their shaders were built, and one section averaged 57.9 FPS the first time and 59.3 the second. The game moves textures around its memory pool with overlapping GPU copies that rely on the console running them in order; splitting those into ordered pieces removed black rectangles from trees and bushes. The app installs the Install Disc's content itself. Multiplayer and Squads are a separate executable that the runtime cannot start. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch: 6.5 s on a clean install, 0.2 s afterwards.

### [MEffect3iOS](https://github.com/ibuhs/MEffect3iOS)

Mass Effect 3, from a new game through the Prologue in Vancouver. In a 10-minute first session on the phone the Prologue held the game's 30 FPS cap in 43 of 53 windows, with a mean of 29.7; two windows near the end fell to about 24 FPS. Both discs carry the same executable, so one build runs either, and the app changes discs itself when the game asks, which has been tested on a Mac from Disc 2 to Disc 1. Besides its C runtime's error jumps, the game needed its rendering thread to sleep while it waits for the GPU's occlusion answers, which brought that thread from a whole core to under a fifth of one on the Mac at the same frame rate. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch: 5.5 s on a clean install, 0.2 s afterwards.

### [GTAIViOS](https://github.com/ibuhs/GTAIViOS)

Grand Theft Auto IV, from a new game to the first save. On a phone that was already hot, 21 of 22 windows ran at 30 FPS and the other at 29.7. An earlier build ran the city at 36–42 FPS and looked worse: the game asks for 30 FPS but then overrides itself, so pictures stayed on screen for uneven times. The port restores the even interval, and lets the render thread sleep where it used to spin. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch.

### [MPayne3iOS](https://github.com/ibuhs/MPayne3iOS)

Max Payne 3, from a new game into Chapter 1. In a 17-minute first session on the phone it ran at 33 FPS, which a 60 Hz display cannot show evenly: the game asks for 30 FPS and then overrides itself, as in Grand Theft Auto IV. The port now holds every picture for two refreshes, and on a Mac that gives an even 30 FPS. Both discs carry the same code, so one build runs either, and the app changes discs itself when the game asks, which has been tested on a Mac from Disc 2 to Disc 1. The game needed nothing else. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch: 5.1 s on a clean install.

### [BadCompanyiOS](https://github.com/ibuhs/BadCompanyiOS)

Battlefield: Bad Company, from the menus into the first mission. In a 13-minute session on the phone the mission held the game's 30 FPS cap in 66 of 78 windows, and the rest had single pauses of up to 0.6 s while new shaders compiled. The other ports avoid those pauses only for shaders someone has already recorded by playing. Here a tool reads the shader list in each level's files and generates the records for the whole campaign, and in a short second session no draw in the mission waited for a shader. That session ended when the phone ran out of memory, because the first launch kept everything it had built; the driver now saves and frees it first, which has been tested on a Mac. Two waiting loops that each used up to a whole core now sleep.

### [BadCompany2iOS](https://github.com/ibuhs/BadCompany2iOS)

Battlefield: Bad Company 2, from the menus into its first mission, Operation Aurora. In a five-minute session on a warm phone the mission ran at a mean of 29.8 FPS against the game's 30 FPS cap, with single pauses of up to 0.3 s while new shaders compiled. The game is a launcher and two modules translated separately, and shares enough code with Battlefield 3 that the same event fix went in before the first run. An earlier session fell to 23 FPS for 25 seconds with neither the processor nor the GPU looking busy; the app now tells iOS which of the game's threads the screen is waiting on, and the next session had no such drop.

### [BattlefieldHardlineiOS](https://github.com/ibuhs/BattlefieldHardlineiOS)

Battlefield Hardline's campaign, from the menus into its Prologue, which ran at a mean of 28.2 FPS on a phone that was still cool, against the game's 30 FPS cap. It is built like Battle4iOS: a launcher and three modules translated separately, and HD Content packages from Disc 1 installed by the app. In the first build cutscenes fell behind their sound, because the game's movie player can only advance one picture per game frame when it has two to work with; the app gives it five, and picture and sound now stay together at any frame rate. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch.

### [InjusticeiOS](https://github.com/ibuhs/InjusticeiOS)

Injustice: Gods Among Us Ultimate Edition, from the menus into fights. On a Mac, fights ran at 60 FPS in most windows, with dips while new shaders compiled. The game is a single executable. Its scripting runs on Xbox fibers, which translated code cannot switch between in place, so the game's fiber routines are replaced with the runtime's native ones, and one function whose tail sits inside its neighbour had to be declared to the code generator.

### [HPHBPiOS](https://github.com/ibuhs/HPHBPiOS)

Harry Potter and the Half-Blood Prince, from the menus into the opening of the story. On a hot phone every gameplay window held the game's 30 FPS cap and its movies ran at 60; on a Mac the story was played on to the walk up to the castle. The game is a single executable. Its main and drawing threads pass one semaphore back and forth, and each could take back its own signal, which left a black screen at boot and a crash after movies; the app now gives each signal to the thread that was waiting. Two waits that spun a core now sleep. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch: 1.8 s on a clean install, 0.1 s afterwards.

### [HPDH1iOS](https://github.com/ibuhs/HPDH1iOS)

Harry Potter and the Deathly Hallows Part 1, from the menus into the opening of the story. In a first session on the phone the movies held the game's 30 FPS cap, and about 5.5 minutes of play averaged 29.6 FPS, with 27 of 34 windows at the cap and pauses of up to 1.7 s in the others. On a Mac all 15 local challenges and every story mission, up to the credits, were loaded and played for a few seconds through the mission loader the developers left in the executable; no mission after the opening has been played through. The game is a single executable. It sizes its own memory pool from the memory it is told is free, and the runtime's usual limit made one challenge run out and crash, so the app lifts that limit. As in Battle4iOS, the recorded shaders are built behind a progress screen at launch: 4.2 s on a clean install.

### [HPDH2iOS](https://github.com/ibuhs/HPDH2iOS)

Harry Potter and the Deathly Hallows: Part 2, from the menus into Gringotts. In a first session on the phone the menus, the movies and the first 50 seconds of play held the game's 30 FPS cap. On a Mac every story level was loaded, from Gringotts to the credits, by playing a little of each mission and then calling a mission-complete command the developers left in the executable; no mission has been played through. That run also recorded the shaders, and the phone met none that were missing. The game is a single executable. Besides its C runtime's error jumps and the graphics library's wait for the GPU, it needed one change: every movie opened with a green picture, because the player drew its video textures before the first one was decoded, and they now start black. As in Battle4iOS, the recorded shaders are built behind a progress screen at launch: 2.9 s on a clean install.

### [HPOPiOS](https://github.com/ibuhs/HPOPiOS)

Harry Potter and the Order of the Phoenix, from the menus into the start of the story. In a first session on the phone, the first 3 minutes of a new adventure held the game's 30 FPS cap and the movies ran at 60; on a Mac the story was played on through the dementor fight to the kitchen at Grimmauld Place. The game is a single executable. While a scene loads, it can queue sound commands faster than they are played and write past the end of the queue, which sometimes crashed it after the dementor fight; the app now makes it wait until there is room. As in Battle4iOS, every shader recorded so far is built behind a progress screen at launch: 0.5 s on a clean install.

### [Skate3iOS](https://github.com/ibuhs/Skate3iOS)

Skate 3, from the menus into the career and free skating. In a 5.5-minute session on the phone, with no shaders recorded beforehand, the 36 windows of skating averaged 59.9 FPS against the game's 60 FPS cap, with about one CPU core in use. On a Mac, 36 locations across the three districts were loaded and skated in one session. The game has two executables, the second a web browser for its online pages, which need Xbox LIVE. Two things had to be declared to the code generator: a switch with 643 cases, longer than it reads by default, and 22 tiny functions it had merged with the code after them. As in Battle4iOS, the app builds its stored shaders behind a progress screen at launch.

### [FightNight3iOS](https://github.com/ibuhs/FightNight3iOS)

Fight Night Round 3, from the menus into the ring. In two short sessions on the phone every gameplay window held the game's 30 FPS cap. On a Mac a career was started, trained for, fought over four rounds to the judges' scores and resumed after a relaunch. The game is a single executable. Its audio thread marked each buffer as handed over only after handing it over, which could stop the sound and leave a loading screen up for good; the app now sets the mark first. Crowds no longer crash the arena loader, which could not cope with an angle that came out as not a number. As in Battle4iOS, every shader recorded so far is built behind a progress screen when the app starts, in 1.8 seconds on the first launch.

### [KongiOS](https://github.com/ibuhs/KongiOS)

Peter Jackson's King Kong, an Xbox 360 launch title, from the menus through its opening chapters. On a warm phone they averaged 29.7 FPS against the game's 30 FPS cap, with less than half a processor core in use. The game is a single executable and needed no fix beyond the graphics library's wait for the GPU. It also shows what the recorded shaders are for: the same phone first played a build without any and met single pauses of up to a second, and with them the longest was 0.3 s, in a place not recorded yet. As in Battle4iOS, they are built behind a progress screen at launch, which took 9 s the first time.

### [WolfensteiniOS](https://github.com/ibuhs/WolfensteiniOS)

Wolfenstein, Raven Software's 2009 shooter on id Tech 4, from the menus through its opening mission. In one 15-minute run on the phone the train station mission averaged 30.0 FPS, the game's cap, with about one processor core in use and the phone still cool. The campaign is a single executable and needed no fix beyond the graphics library's wait for the GPU; multiplayer is a second executable that is not translated. The retail game still contains the engine's console commands, so on a Mac all 23 campaign maps were loaded through them and their shaders recorded. As in Battle4iOS, the app builds the recorded shaders behind a progress screen at launch, in 1.7 seconds the first time.

### [NCA14iOS](https://github.com/ibuhs/NCA14iOS)

NCAA Football 14, from the menus into a match. The game runs plays at 60 pictures a second and replays and close-ups at 30. In a first 3-minute session on the phone it kept both rates: of the 4,800 pictures measured in the match, 26 stayed up too long. On a Mac, matches by day, in rain and in snow, a Road to Glory career, an offline Dynasty and the skills trainer were played. The game is a single executable. About one start in four stayed on a black screen, because the threads of EA's movie player took each other's wake-ups; the app now hands them out in the order the threads arrived, as the console does. Leaving a match no longer crashes on a list of online servers that was never loaded. As in Battle4iOS, the app builds the recorded shaders behind a progress screen at launch, in 3.7 seconds the first time.

### [SleepingDogsiOS](https://github.com/ibuhs/SleepingDogsiOS)

Sleeping Dogs, United Front Games' open-world story of an undercover policeman in Hong Kong, from the menus through the start of its story. In a 16-minute first session on the phone, 95 of 96 ten-second windows held the game's 30 FPS cap, with about 1.7 processor cores in use. On a Mac the story ran on through its first fights to the collections in the night market, at the same rate among the crowds. The game is a single executable. Every launch that found a save crashed after the title screen, because the game opens its saves once under the name of the drive it runs from, and closing them took the disc away with them; the app now refuses that one name. As in Battle4iOS, the app builds the recorded shaders behind a progress screen at launch, in 3.6 seconds the first time.

### [MarvelUltimateiOS](https://github.com/ibuhs/MarvelUltimateiOS)

Marvel: Ultimate Alliance, the Gold Edition of Raven Software's team brawler, from the menus into its story. In a first session of under 3 minutes on the phone, the opening minute of play held 30 FPS with no frame over 48 ms. On a Mac all 76 zones and all 34 comic missions were loaded through the command console the developers left in the game, and fought in for about 30 seconds each without a crash, with ten different teams. The game is a single executable. It crashed while loading its first level, because the thread that streams sounds woke for requests that did not exist. Its frame limiter read the clock in a loop and kept a whole processor core busy; the app now lets it sleep and shows every picture for the same time. As in Battle4iOS, the app builds the recorded shaders behind a progress screen at launch, in 7.0 seconds the first time.

### [SpecOpsiOS](https://github.com/ibuhs/SpecOpsiOS)

Spec Ops: The Line, Yager's third-person shooter on Unreal Engine 3, from the menus through the prologue into its first chapter. In a 12-minute first session on a warm phone, play averaged 30.0 FPS, the game's cap, with about 1.2 processor cores in use. On a Mac every campaign map was opened at the checkpoints the developers left in the level scripts, up to the epilogue, and the shaders recorded. The game is a single executable. Its scripts rely on a console's loading times: levels that loaded in under a second left the title screen on its loading circle and the fifth chapter on a black screen, each waiting for something that had been asked for too early. The app now makes those requests again. As in Battle4iOS, the recorded shaders are built behind a progress screen at launch, which took 48 seconds the first time.

### [SpidermanSDiOS](https://github.com/ibuhs/SpidermanSDiOS)

Spider-Man: Shattered Dimensions, Beenox's 2010 action game across four Spider-Man universes, from the menus into the opening of a new game. In a 6-minute first session on the phone the opening averaged 29.8 FPS against the game's 30 FPS cap, with under one processor core in use and single pauses of up to 0.9 seconds. On a Mac the first four levels, one from each universe, were run from checkpoint to checkpoint with a test command; the levels after those have not been tried. The game has two executables, one for the engine and one for the game itself, and needed no corrections to the translated code beyond its C runtime's error jumps. As in Battle4iOS, the recorded shaders are built behind a progress screen at launch, which took 4.7 seconds the first time.

### [SpidermanEOTiOS](https://github.com/ibuhs/SpidermanEOTiOS)

Spider-Man: Edge of Time, Beenox's 2011 action game with two Spider-Men in two times. In two sessions of 2.5 and 3 minutes on the phone it averaged 29.9 and 29.8 FPS against the game's 30 FPS cap. On a Mac 73 of its 158 checkpoints, spread over the whole story, were opened and played by script. The game itself is a library next to the engine, translated into a library of its own. Some cutscenes draw to over a hundred differently shaped targets, which the renderer kept until the title ended; it now frees the unused ones. A Cheats panel has invincibility, stamina, one-hit kills, upgrades and a skip to the next checkpoint.

### [SpidermanFOFiOS](https://github.com/ibuhs/SpidermanFOFiOS)

Spider-Man: Friend or Foe, Next Level Games' 2007 brawler in which Spider-Man fights next to his old enemies. On a Mac 101 of its 103 areas, in all five worlds, were opened and played by script, with a mean of 58.9 FPS. It has not been played on an iPhone. A thread that waited for the GPU without a pause had held a whole core.

### [SpidermanWOSiOS](https://github.com/ibuhs/SpidermanWOSiOS)

Spider-Man: Web of Shadows, the 2008 open-city game with the red and the black suit. On a Mac 46 missions from every act were opened and played by script, with a mean of 29.9 FPS against the game's 30 FPS cap. It has not been played on an iPhone. It shares the engine of Spider-Man 3, and that port's fixes for its job queue and its sound carried over.

### [WolverineiOS](https://github.com/ibuhs/WolverineiOS)

X-Men Origins: Wolverine – Uncaged Edition, Raven Software's action game on Unreal Engine 3, from the menus into the opening of the story. On the phone the first six minutes of a new game averaged 29.8 FPS against the game's 30 FPS cap, with about 1.1 processor cores in use. On a Mac all 170 checkpoints in the game's own list were loaded with a test command, up to the last boss, and the shaders recorded. The app also stops all GPU work when it leaves the foreground: without that, iOS drops the work and the game stands still after returning to it. As in Battle4iOS, the recorded shaders are built behind a progress screen at launch, which took 21 seconds the first time and 0.2–0.3 seconds after that.

### [Spiderman3iOS](https://github.com/ibuhs/Spiderman3iOS)

Spider-Man 3, Treyarch's open-city game of the 2007 film. In a 15-minute first session on the phone it averaged 29.9 FPS against the game's 30 FPS cap, with the GPU at most 42% busy and 0.6–1.5 processor cores in use. Its sound library missed the play position when the audio device took several blocks at once, which slowed all sound down and left the tutorial waiting for its narrator; spacing out the requests fixed it. On a Mac every story mission up to the last fight was started with a test command and the shaders recorded. The recorded shaders are built behind a progress screen at launch, which took 34 seconds the first time and 0.6–1.5 seconds after that.

### [GTAViOS](https://github.com/ibuhs/GTAViOS)

Grand Theft Auto V, from a new game into Los Santos. In a 24-minute first session on the phone, play averaged 29.9 FPS against the game's 30 FPS cap, and 28.7 once the phone was hot. On a Mac the prologue and Franklin's first mission were played and 30 places around the map visited. The Install disc's 8.3 GB of packages are used where they are, without unpacking. Two faults in the game's sound are corrected: streams that ended one frame short and stopped the story at its second cutscene, and sounds that jumped to full volume through walls. As in Battle4iOS, the recorded shaders are built behind a progress screen at launch, which took 14 seconds the first time and 0.4 seconds after that.

### [AmazingSpidermaniOS](https://github.com/ibuhs/AmazingSpidermaniOS)

The Amazing Spider-Man, Beenox's 2012 open-city game that follows the film, from a new game into its story. In a 33-minute first session on a warm phone, 24 minutes of play averaged 29.6 FPS against the game's 30 FPS cap with about 1.1 processor cores in use; the slow moments were single pauses of up to 0.8 seconds for shaders seen for the first time. New Game at first never left its loading screen, because every sound ended one frame short and the narration never reported that it had finished; a frame of silence fixed it. The renderer stops when the app is left, so the game goes on after a return to it. On a Mac 56 missions from all 13 chapters were opened with the game's own mission list and the shaders recorded. The recorded shaders are built behind a progress screen at launch, which took 59 seconds the first time.

### [AmazingSpiderman2iOS](https://github.com/ibuhs/AmazingSpiderman2iOS)

The Amazing Spider-Man 2, Beenox's 2014 open-city game, from a new game into its second mission. In an 8-minute session on the phone, 7 minutes of play averaged 29.9 FPS against the game's 30 FPS cap, with the GPU 29–87% busy, about 1.3 processor cores in use and no frame over 0.25 seconds. It runs on the same engine as the first game, so the fix for sounds that end one frame short came along with it. On a Mac 55 of the 59 entries in the game's story list were opened with a test command and the shaders recorded. The recorded shaders are built behind a progress screen at launch, which took 76 seconds the first time and 0.9 seconds after that.

### [LanterniOS](https://github.com/ibuhs/LanterniOS)

Green Lantern: Rise of the Manhunters, Double Helix's 2011 action game, from the menus into the opening of a new game. In a first session on the phone, 3.7 minutes of play ran at 30.0 FPS throughout, the game's cap, with about one processor core in use. On a Mac all ten levels were opened with a test command and played briefly by a script, and the shaders recorded. The game's sound library, FMOD, needed most of the work: its requests had to come at an even pace before speech ran at the right speed, and one of its file flags is now updated atomically, after a level restart that never ended. As in Battle4iOS, the recorded shaders are built behind a progress screen at launch, which took 6.4 seconds the first time.

### [AssassinsCreed2iOS](https://github.com/ibuhs/AssassinsCreed2iOS)

The GOTY campaign reached Abstergo on macOS, completed the first Animus prompts and reloaded a checkpoint. Build 3 resumed on the Duo after 8.7 seconds in Settings. The next 300 frames at the title averaged 30 FPS during an 81-second session at heat 2.

### [AssassinsCreedBrotherhoodiOS](https://github.com/ibuhs/AssassinsCreedBrotherhoodiOS)

The Mac build reached Mass Exodus, activated Eagle Vision and reloaded the vault checkpoint. On the Duo, the game resumed after ten seconds in Settings and reached the story recap. The first launch prebuilt 475 shaders and 1,694 pipelines in 34.058 seconds. Multiplayer and Uplay use separate executables and are unsupported.

### [AssassinCreedRevelationsiOS](https://github.com/ibuhs/AssassinCreedRevelationsiOS)

Assassin's Creed Revelations uses the campaign executable. The Mac build reloaded an Animus Island save and reached Sequence 1 in Masyaf. On the Duo the title screen returned to 30 FPS after eight seconds in Settings. Build 2 took 6.81 seconds to prepare 586 recorded pipelines on a clean installation and 87 ms on the next launch. The four-minute island measurement includes standing still and predates the change to strict visibility queries.

### [AssassinsCreed3iOS](https://github.com/ibuhs/AssassinsCreed3iOS)

Assassin's Creed III's single-player campaign, from the menus through the opening movies into the jungle outside the temple, on a Mac. The disc's `default.xex` is only a launcher, so the app starts the campaign executable directly; multiplayer is a separate executable with its data on Disc 2 and is not available. Like the earlier Assassin's Creed games, it needed strict visibility queries: with the fast ones the iPhone uses by default, whole frames lost the rock and ground. In eight minutes there, 90 of 96 windows held 59.9–60.1 FPS. As in Battle4iOS, the recorded shaders are built behind a progress screen at launch.

### [CaptainAmericaiOS](https://github.com/ibuhs/CaptainAmericaiOS)

Captain America: Super Soldier, SEGA's 2011 game of the first film, from the title through the opening scene into the prologue's trenches on a Mac, with fights, a restart from a checkpoint and a save loaded after a restart. In 26 minutes there, 295 of 302 windows held 59.9–60.1 FPS. The game's Direct3D library polled the GPU without rest and kept a whole core busy; a short sleep in that wait brought the render thread down to a fifth of a core. On the Duo, in Xenith, 7.7 minutes from the title into the prologue held 59.8–60.1 FPS in 86 of 91 windows, with the longest frame at 163 ms; the 314 recorded pipelines were built in 2.1 seconds before the title.

### [CODAdvancedWarfareiOS](https://github.com/ibuhs/CODAdvancedWarfareiOS)

Call of Duty: Advanced Warfare's campaign, from the title through the drop pod into the first mission in Seoul on a Mac, with a failed prompt, checkpoint and mission restarts and Resume Game after a restart. The retail executable kept the engine's command system, so a test command opened the 15 other campaign maps one after another and a script played each for three minutes: 537 of 724 windows held 59.9 FPS or more, the GPU at most 32% busy. The app installs the install disc's two packages, with the texture packs and loading movies, at the first launch. Multiplayer and Exo Survival are a separate executable and close the game. As in Battle4iOS, the 6,548 recorded pipelines are built behind a progress screen at launch.

### [DevilMayCry4iOS](https://github.com/ibuhs/DevilMayCry4iOS)

Devil May Cry 4, Capcom's 2008 action game, from the title through the opening films into the first fight on a Mac, with a save loaded after a restart. A test command in the Mac build opened all 20 missions, Bloody Palace and 82 rooms, each played for about 25 seconds by a scripted gamepad without a crash, which also recorded 11,664 pipelines for the startup build. In a 17-minute session there, 178 of 194 windows held 59.5 FPS or more; the others were loading and films. The game needed one hook, a short sleep where its Direct3D library polled the GPU without rest.

### [XMenOfficialGameiOS](https://github.com/ibuhs/XMenOfficialGameiOS)

X-Men: The Official Game, Z-Axis's 2006 game of the third film, with Wolverine, Iceman and Nightcrawler, from a new profile into the first mission on a Mac, with the profile loaded after a restart. The executable still contains the developers' mission list, so a test command in the Mac build opened all 31 levels, each played for two and a half minutes by a scripted gamepad without a crash. In a first launch of about 4 minutes on a hot phone, 40 of 44 windows held 59.5 FPS or more with the GPU at most 41% busy, and the session needed no shader that had not been recorded on the Mac. The game's sound streaming thread never rested and held a whole processor core; two hooks let it sleep.

### [SplinterCellBlacklistiOS](https://github.com/ibuhs/SplinterCellBlacklistiOS)

Tom Clancy's Splinter Cell: Blacklist, Ubisoft Toronto's 2013 stealth game, from a new game into the opening mission on the phone. The game takes turns between its two discs, so the app keeps both images and answers the game's request for the other one by itself. In a first launch of 7 minutes, 13 of 19 gameplay windows held the 30 FPS cap with a mean of 29.3; most of the slower ones were building new shaders. On a Mac, every campaign mission and eight side missions were opened and played for short stretches without a crash. The fixes: a menu jump table translated wrongly, a wait on the GPU that held a whole processor core, and a race when threads are named.

### [LOTRConquestiOS](https://github.com/ibuhs/LOTRConquestiOS)

The Lord of the Rings: Conquest, Pandemic Studios' 2009 battle game. In a first launch of just over 2 minutes on the phone, 7 of 9 windows held the 30 FPS cap, with the GPU at most 61% busy. On a Mac all 15 missions of both campaigns, the training and the 13 Instant Action maps were opened and played for about two minutes each by a scripted gamepad without a crash, which recorded 5,124 pipelines for the startup build; that build took 34.8 seconds on the phone. The fixes: four jump tables read past their ends, a wait for visibility answers that held a whole processor core, and a copier that kept retrying to fill a hard disk cache that does not exist.

### [BattleForMiddleEarth2iOS](https://github.com/ibuhs/BattleForMiddleEarth2iOS)

The Lord of the Rings: The Battle for Middle-earth II, EA's 2006 strategy game. In a first launch of under two minutes on a cool phone, the menus and the start of the Rivendell mission ran at the game's 30 FPS cap with the GPU at most 21% busy. The engine still accepts the developers' start map, so a Mac test command opened all 16 campaign missions and 17 skirmish maps, and recorded 626 pipelines for the startup build, which took 3.3 seconds on the phone. The fixes: a sound mixer that waited for ever for a missing piece of sound, a late buffer mark that stopped the sound and then crashed skirmishes, and a frame limiter that kept a processor core busy.

### [WatchDogsiOS](https://github.com/ibuhs/WatchDogsiOS)

Watch Dogs, Ubisoft's 2014 open-world game. In a first launch of 14 minutes on a hot phone, the last eight minutes of play averaged 29.96 FPS against the game's 30 FPS cap, with the GPU 43–81% busy and a longest frame of 148 ms. A console copies 7 GB from the install disc before playing; the app reads that disc where it is. A Cheats panel over the running game switches invincibility, unlimited ammunition, Focus and battery, an indestructible car and the police, partly with the developers' own flags that the retail program still reads. On a Mac, most missions of the first two acts were opened and played for short stretches, and 6,472 recorded pipelines were bundled; building them took 77.6 seconds on the phone the first time. The fixes: memory requests at exact addresses that the runtime rounded up by a page, a wait on the GPU without a pause, and a race when threads are named.

### [NarutoStorm2iOS](https://github.com/ibuhs/NarutoStorm2iOS)

Naruto Shippuden: Ultimate Ninja Storm 2, CyberConnect2's 2010 fighting game. A 4.5-minute session on an iPhone Duo held 30 FPS, with a mean of 29.98 over its last 2.7 minutes and about one processor core busy. On a Mac the Hidden Leaf Village, a Free Battle, five story battles and all nine boss battles were opened. The first fight used to stop the game: nine functions that only jump through a table of functions had been translated as if the table belonged to them, and nine hooks now make that jump. One crash while skipping the opening cutscenes on the Mac is not diagnosed.

### [NarutoStorm3iOS](https://github.com/ibuhs/NarutoStorm3iOS)

Naruto Shippuden: Ultimate Ninja Storm 3 Full Burst, CyberConnect2's 2013 fighting game. A first launch of 4 minutes on a hot iPhone Duo averaged 29.8 FPS against the game's 30 FPS cap, with the GPU 10–65% busy and about one processor core in use. On a Mac the story's prologue was played, two of its battles in part, and free battles between random teams on 13 of the 40 stages. The game needed only a sleeping wait for the GPU and a guard for thread names. One crash on the mode menu on the Mac, after opening and leaving Online Battle, is not diagnosed. The recorded shaders are built behind a progress screen at launch, which took 4.5 seconds the first time.

### [WarInTheNorthiOS](https://github.com/ibuhs/WarInTheNorthiOS)

The Lord of the Rings: War in the North, Snowblind's 2011 action role-playing game, at the start of its story on the phone. In two sessions there, the menus ran at 60 FPS and play held the game's 30 FPS cap with about 0.6 processor cores busy, except where shaders were missing from the recorded store: those stretches fell to 15.7–27.5 FPS with pauses of up to 2.5 seconds. On a Mac a test command opened all 26 story levels and put the player on their waypoints, and the store grew to cover everything both sessions had asked for; that store has not been played on the phone. The fixes: two memory heaps that ran out while a level loaded, conversations whose spoken lines never played, a crash while starting, and waits that held processor cores.

### [LastRemnantiOS](https://github.com/ibuhs/LastRemnantiOS)

The Last Remnant, Square Enix's 2008 role-playing game on Unreal Engine 3. One session of about 4 minutes on the phone showed the title and the opening film at the game's 30 FPS cap and reached the first battle. On a Mac the opening was played to free play and a save, and over 100 places, monster fights and a story battle were opened with the developers' own commands; one fight there ended in a crash that is not diagnosed. The app keeps both disc images and changes between them by itself. The fixes: light missing from whole triangles of faces, saves that always failed, the disc change, and missing memory barriers where the rendering thread takes its commands.

### [IncredibleHulkiOS](https://github.com/ibuhs/IncredibleHulkiOS)

The Incredible Hulk, Edge of Reality's open-city game of the 2008 film. On an iPhone Duo its first session held the game's 30 FPS cap, a mean of 29.98 over the last five minutes, with the GPU 23–43% busy. On a Mac it played the opening, Manhattan, a save continued after a relaunch, and all 80 missions and six levels, opened through the game's own mission control and played for about a minute each. The SEGA logo never ended until the runtime's memory limit was lifted, and the app never closed until the wait for the GPU learned to stop. One crash on a physics thread is not diagnosed; memory fences and a guard are in place there. The recorded shaders are built behind a progress screen at launch.

### [Payday2iOS](https://github.com/ibuhs/Payday2iOS)

PAYDAY 2, Overkill's 2013 heist shooter, on its Diesel engine. A first launch of 4.5 minutes on a hot iPhone Duo played the safe house at a mean of 59.9 FPS, with the GPU 42–85% busy and no pause for a shader. On an Apple Silicon Mac heists ran at 60 FPS with the GPU 11–15% busy; the game itself asks for up to 130, so the port caps it at 60 or 30, as the player chooses. A script opened every heist on the disc, the escapes and the safe house included, and walked through each for about 70 seconds with the police called, 27 visits without a crash. The game's Lua scripts report errors with C++ exceptions, which the runtime does not support, so the port runs those calls itself. Online play needs Xbox LIVE; Crime.net Offline plays the same heists with the computer-controlled crew.

### [PiratesAtWorldsEndiOS](https://github.com/ibuhs/PiratesAtWorldsEndiOS)

Pirates of the Caribbean: At World's End, Eurocom's 2007 game of the second and third films, from a new game into the opening in the prison on a Mac, with the save loaded after a restart. In a first launch of about 5 minutes on a slightly warm iPhone Duo, 23 of 27 windows held 30.0 FPS, the game's cap, with the GPU at most 41% busy. A test command in the Mac build opened 34 worlds, sword fights on the ships included, each played by a scripted gamepad without a crash, which also recorded 1,358 pipelines for the startup build. With a saved profile the game crashed in 12 of 18 starts, because it was handed more profile data than it had made room for; one hook gives it a larger buffer. Two more let its Direct3D library sleep while it waits for the GPU and remove a green line at the edge of every film.

### [EvilWithiniOS](https://github.com/ibuhs/EvilWithiniOS)

The Evil Within, Tango Gameworks' 2014 survival horror game on id Tech 5. A first session of 100 seconds on the phone ran at 28.0 to 29.9 FPS with flickering scenery; the renderer now waits for the engine's visibility queries, which stopped the flicker on a Mac. Also on a Mac: the title, the menus, the opening and a save continued after a relaunch, and 13 chapters opened through the engine's own commands and moved through by a script. The engine's virtual texture code uses two byte-reversing instructions that ReXGlue does not translate, so the port writes them out; the game is told that it is installed, which saves a 4.8 GB copy at the first start; and the queue that hands work to the engine's threads got the memory barriers that Apple's processors need and the console's did not.

### [PrinceCaspianiOS](https://github.com/ibuhs/PrinceCaspianiOS)

The Chronicles of Narnia: Prince Caspian, Traveller's Tales' 2008 action game of the film. In a first launch of about 2.5 minutes on a hot phone, the first level set ran at the 30 FPS cap with no frame over 37 ms, the GPU 22–60% busy and at most 1.1 GB of memory in use. On a Mac all 42 missions were opened from the level hall and played by a script without a crash, which recorded 1,781 pipelines for the startup build; building them took 29.2 seconds on the phone. Some launches stayed on a black screen, because a loading thread could start before the game had stored the number it needs; the threads now wait for it. The windows of the level hall flash green for a single frame now and then, with the cause not found.

### [TerminatorSalvationiOS](https://github.com/ibuhs/TerminatorSalvationiOS)

Terminator Salvation, GRIN's 2009 third-person shooter of the film, on its Diesel engine. The first launch on a warm iPhone Duo averaged 55.9 FPS over three and a half minutes, at most 60, with the GPU mostly above 80% busy. On a Mac a script opened all 18 levels at 51 checkpoints and played each for over a minute; level 2 averaged 56.1 FPS over five minutes, at most 60, with the GPU at most 32% busy. The port fixes a black screen at the start, where the game's sound engine was closed while it was still being asked for sound, and keeps a script error from ending the app. The recorded shaders are built behind a progress screen at launch.

### [SaintsRow3iOS](https://github.com/ibuhs/SaintsRow3iOS)

Saints Row: The Third, Volition's 2011 open-world game, from The Full Package. Its first session on an iPhone Duo lasted 2.5 minutes: the recorded shaders were built in 49.5 seconds, and once the game had loaded it ran at 29.7–30.1 FPS for 40 seconds, using 1.7 GB of memory at most. The rest of the testing was on a Mac. The second disc's title update is applied to the executable before translation and mounted again at launch, and the four add-on packages are read where they are. A script opened 32 missions through the game's own Lua functions, most at their later checkpoints too, and moved through the city by day and night. The game has no frame limit of its own, so the port holds it at 30 FPS, or at 60 if the player chooses. Two threads that spun while they waited, one for the network and one for the sound mixer, now sleep.

### [SaintsRow4iOS](https://github.com/ibuhs/SaintsRow4iOS)

Saints Row IV, Volition's 2013 open-world game, from the Game of the Century Edition. Its first phone session, 6 minutes, ran without a crash and held 30 FPS for the last 3.5 minutes. The second disc's title update is applied to the executable before translation and mounted again at launch, and the eight add-on packages are read where they are. A script opened every story mission through the game's own Lua functions and played each for a minute or two. The game leaves play uncapped and ran unevenly at 30 to 49 FPS; the port turns its own V-Sync on for an even 30 FPS at about half the GPU work. A network thread that took a whole core without a connection now sleeps.

### [IronMan2iOS](https://github.com/ibuhs/IronMan2iOS)

Iron Man 2, SEGA's 2010 action game, through the first mission and into the second. In a first session on the phone, ten minutes of play averaged 30.0 FPS, the game's cap, with the GPU 19–89% busy, at most 1.3 processor cores in use and 6 of 18,300 frames over 50 ms. It uses the same sound libraries as Green Lantern, so the fixes for slow speech and stuck sound files came along with it. On a Mac all eleven mission levels were opened with a test command and played for a few minutes each by a script, most as both Iron Man and War Machine, and the shaders recorded. As in Battle4iOS, the recorded shaders are built behind a progress screen at launch, which took 7.6 seconds the first time.

### [ironManiOS](https://github.com/ibuhs/ironManiOS)

Iron Man, SEGA's 2008 game of the first film, through the desert mission and beyond. In a first session on the phone, the first 11 minutes averaged 59.6 FPS against the game's 60 FPS cap, with the GPU 36–90% busy on a hot phone. The executable still holds a 30 FPS mode of its own that plays at normal speed, and the settings offer it for a cooler phone. Two fixed lists in the shadow renderer that crashed busy scenes are now guarded, and speech needed the same even request pace as in Spider-Man 3. On a Mac all 13 missions were opened with a test command and the shaders recorded. The recorded shaders are built behind a progress screen at launch, which took 7.5 seconds the first time.

### [MetalGearSolid5iOS](https://github.com/ibuhs/MetalGearSolid5iOS)

Metal Gear Solid V: The Phantom Pain, Kojima Productions' 2015 open-world stealth game on the Fox Engine, on a Mac from a new game into the hospital prologue, parts of Episode 1, and free roam in Afghanistan and Africa. The install disc's four packages are read where they are. The port holds the game at an even 30 FPS by asking Direct3D for two refreshes per picture, and puts its idle job threads to sleep. Work on it has stopped; it has not been played on an iPhone, and one crash while loading is not diagnosed.

### [MetalGearSolidHDiOS](https://github.com/ibuhs/MetalGearSolidHDiOS)

Metal Gear Solid HD Collection, the 2011 set with Metal Gear Solid 2, Metal Gear Solid 3 and Peace Walker, on two discs. All three games start on a Mac, and a new game was begun in Metal Gear Solid 2 and Peace Walker. Work on it has stopped: the iPhone app was never built, so nothing here has run on a phone.

### [NFSMostWanted2012iOS](https://github.com/ibuhs/NFSMostWanted2012iOS)

Need for Speed: Most Wanted, Criterion's 2012 game, from the opening film into free driving through Fairhaven. On an iPhone Duo the city ran at its 30 FPS cap, with a mean of 29.9 on a cool phone and 29.3 over 15 minutes on a hot one, where the GPU was up to 90% busy. A small launcher loads the game itself as a module. Three faults were found by playing it on the phone: white flashes from command buffers that the renderer skipped in one half of the picture, screeches from old sound played ahead of new sounds, and a crash when two threads took the same entry from a list.

### [HAWXiOS](https://github.com/ibuhs/HAWXiOS)

Tom Clancy's H.A.W.X, Ubisoft's 2009 flight game, on a Mac: a new campaign, all 19 missions opened by a test command and flown by script over desert, city, jungle and sea, the cameras with the assistance off, and a save loaded after a restart. Two threads could each make the game's one statistics object, which left a processor core busy and the log full of warnings; it is now made once.

### [HAWX2iOS](https://github.com/ibuhs/HAWX2iOS)

Tom Clancy's H.A.W.X 2, from 2010, on a Mac: take-off and flight to the first checkpoint, Continue Story after a restart, and all 20 story missions opened by a test command and flown by script, with the carrier, gunship, night vision and drone sections. A function of two instructions that only a table names had been missed, which ended the app after the opening films.

### [Fable2iOS](https://github.com/ibuhs/Fable2iOS)

Fable II, Lionhead's 2008 role-playing game, on a Mac: a new game with its opening film, a save continued after a restart, and 47 places in Albion opened by a test command and played with fights, spells and different times of day. Its drawing thread kept taking the renderer's lock back before the thread that waited for it could run, which left the screen black for up to 95 seconds; the lock is now handed to the waiting thread, and places load in 3 to 13 seconds.

### [Fable3iOS](https://github.com/ibuhs/Fable3iOS)

Fable III, from 2010, on a Mac: a new game with its opening film up to the castle's terrace, a save continued after a restart, and 43 places opened by a test command and played with fights, spells and different times of day. It needed the second game's fix for the renderer's lock, and one table in its texture unpacker given in full, without which the app ended right after the logos.

### [DarksidersiOS](https://github.com/ibuhs/DarksidersiOS)

Darksiders, Vigil's 2010 action adventure, on a Mac: a new game with its films, Continue after a restart, and 55 regions of the world opened by a test command, caves, the flying section and boss rooms among them. The game makes its graphics command queue a second time while it loads, and the renderer went on from the old place in it, so a loading screen could last forever; a hook now starts both at the same place. The game has no frame limit of its own, so the app adds a 60 or 30 FPS setting.

### [Darksiders2iOS](https://github.com/ibuhs/Darksiders2iOS)

Darksiders II, the 2012 sequel, on a Mac: a new game with its films, Continue after a restart, and 127 regions in seven worlds opened by a test command. It shares the first game's engine and needed the same two pieces: the graphics command queue that is made a second time during loading, and a frame limit of 60 or 30 FPS as a setting.

### [RaceDriverGRIDiOS](https://github.com/ibuhs/RaceDriverGRIDiOS)

GRID, Codemasters' 2008 racing game, on a Mac: races with 8 or 12 cars on 11 circuits and city tracks, one of them to its results, a saved profile after a restart, instant replay and flashback.

### [GRID2iOS](https://github.com/ibuhs/GRID2iOS)

GRID 2, from 2013, on a Mac: the first career races, custom races, touge, faceoff and checkpoint events by day and night, and a saved career after a restart. Four tables in its film player had been read too short and are now given in full, and a sign-in screen that never closed is answered. The game's offer of an online purchase is skipped, as the store cannot be opened; the cars that belong to it stay locked.

### [GRIDAutosportiOS](https://github.com/ibuhs/GRIDAutosportiOS)

GRID Autosport, from 2014, on a Mac: a career race with 16 cars, events in the touring, endurance, open-wheel, tuner, street and demolition derby classes, and a saved career after a restart. It is built on GRID 2's engine and needed most of the same fixes.

### [DishonorediOS](https://github.com/ibuhs/DishonorediOS)

Dishonored, the European Game of the Year Edition on two discs, on a Mac: a new game up to Dunwall Tower, Continue after a restart, and 68 maps of the game and its three story and challenge add-ons, opened by a test command and played for about 40 seconds each. This edition holds the English text but lists only French, German, Italian and Spanish, so the game answered in French on an English device. It now shows English text and takes the voices from the languages the disc has. The second disc holds the title update, which the app needs to start.

### [UltraStreetFighter4iOS](https://github.com/ibuhs/UltraStreetFighter4iOS)

Ultra Street Fighter IV, Capcom's 2014 fighting game, on a Mac: an Arcade run into the sixth fight, trials, two players on two controllers, and 46 matches of the computer against itself that took in all 44 characters and all 28 stages. Everything is on the disc. The game's frame timer kept a processor core busy between the finished picture and the screen; the app now sleeps through most of that wait and measures how late its sleeps end, because a fixed margin cost 1.6 frames a second. The touch controls show the six punches and kicks in two rows.

### [DeusExHumanRevolutioniOS](https://github.com/ibuhs/DeusExHumanRevolutioniOS)

Deus Ex: Human Revolution, the Director's Cut on two discs, on a Mac. A test command opened 56 areas from every part of the story and The Missing Link, each played for about 25 seconds without a crash, which recorded 10,583 pipelines for the startup build. The app changes between the two discs by itself. Characters blinked to flat gold shapes, because the renderer read vertices from the game's memory after the game had written the next frame over them; the app now copies them when each command is read.

### [GhostReconFutureSoldieriOS](https://github.com/ibuhs/GhostReconFutureSoldieriOS)

Tom Clancy's Ghost Recon: Future Soldier, Ubisoft's 2012 tactical shooter, on a Mac. A test command opened the prologue and the twelve missions after it, and a script played them for a few minutes each, with fights, failures and returns to the last checkpoint. The game keeps its compiled mission scripts in a second program on the disc, which the port translates as well. Ground and rock vanished for single frames with the renderer's fast visibility answers, so this port uses the exact ones.

### [HaloReachiOS](https://github.com/ibuhs/HaloReachiOS)

Halo: Reach, Bungie's 2010 shooter. A first launch of 3.5 minutes on an iPhone Duo went through the menus into the first mission without a crash, at a mean of 28.4 FPS with pauses of up to 2.7 seconds while new shaders were built. On a Mac a new game, checkpoints, Resume after a relaunch, Firefight and a custom game of Slayer were played. Work on it has stopped. In three later missions large parts of the picture turned into a pattern of wrong colors on the Mac, and the cause is not known.

### [Halo4iOS](https://github.com/ibuhs/Halo4iOS)

Halo 4, 343 Industries' 2012 shooter, on a Mac. A test command opened all 77 start points of the campaign, and a script played each for about 20 seconds at about 30 FPS. Two faults only showed while new shaders held up the renderer: the game stopped waiting for a frame after one second and locked up the GPU, and a list of replaced scenery ran full. Both are fixed. With the second disc's packages the Infinity menu opens and a custom game starts, but its opening film sometimes crashes the game, cause not found. Work on it has stopped, and it has not been played on an iPhone.

### [NarutoStormRevolutioniOS](https://github.com/ibuhs/NarutoStormRevolutioniOS)

Naruto Shippuden: Ultimate Ninja Storm Revolution, CyberConnect2's 2014 fighting game, on a Mac from the intro through the menus, Free Battle and the Ninja World Tournament's island. A script played computer-against-computer team matches on all 39 stages; in 100 minutes of them, 503 of 592 windows held the game's 30 FPS cap, the GPU at most 17% busy. Two matches had crashed as one ended and the next began, with a model drawn while one of its textures was not loaded; such a draw is now skipped for one frame. As in Battle4iOS, the 610 recorded pipelines are built behind a progress screen at launch: 8.6 seconds on the iPhone Duo's first launch, after which 3.5 minutes on a warm phone held 30 FPS in 15 of 19 windows and never fell below 28.7.

### [LegoHarryPotter14iOS](https://github.com/ibuhs/LegoHarryPotter14iOS)

LEGO Harry Potter: Years 1-4, Traveller's Tales' 2010 game of the first four films. A first session on the phone, 10 minutes, averaged 59.7 FPS at the game's 60 FPS cap with the GPU 22–91% busy and at most 1.35 GB of memory in use; the longest pause, 566 ms, came with new shaders. On a Mac the game runs from the title through a new game and its first levels, and a save loads after a relaunch. A test command opens any level of the game's own list, and a script has visited 184 of its 371 entries. As in LegoHarryPotter57iOS, two of the game's threads could each wait for the other while a level was read from the disc, so a loading screen lasted for ever; that is fixed. As in Battle4iOS, the recorded shaders are built behind a progress screen at launch, which took 11.4 seconds for the 1,100 pipelines of that first version.

### [LegoHarryPotter57iOS](https://github.com/ibuhs/LegoHarryPotter57iOS)

LEGO Harry Potter: Years 5-7, Traveller's Tales' 2011 game of the last four films, on a Mac from the title through a new game and its first playable level. A test command opens any level of the game's own list, and a script has played 102 levels, hubs and cutscene sets for about 36 seconds each without a crash in play. Loading screens could last for ever, as two of the game's threads each waited for the other while a level was read from the disc; that is fixed. In a first session on the phone, 17 minutes averaged 29.9 FPS with the GPU 19–67% busy; the longest pause, 576 ms, came with new shaders. The picture flickered in the flight over London, cause not yet found. As in Battle4iOS, the recorded shaders are built behind a progress screen at launch, which took 43.6 seconds for 3,291 pipelines.

## Ports by other developers

Xbox 360 recompilations with iOS builds by [n-elnouby](https://github.com/n-elnouby). They are separate projects, not made or tested by me; see each repository for its own state and instructions. The iOS work is on each repository's `ios-port` branch.

| Project | Game | iOS guide |
| --- | --- | --- |
| [**LostOdysseyRecomp**](https://github.com/n-elnouby/LostOdysseyRecomp/tree/ios-port) | Lost Odyssey | [docs/IOS.md](https://github.com/n-elnouby/LostOdysseyRecomp/blob/ios-port/docs/IOS.md): iOS and macOS, including iCloud saves |
| [**re-bluedragon**](https://github.com/n-elnouby/re-bluedragon/tree/ios-port) | Blue Dragon | [docs/IOS.md](https://github.com/n-elnouby/re-bluedragon/blob/ios-port/docs/IOS.md): iOS and macOS, including iCloud saves |
| [**HaloWarsiOS**](https://github.com/ibuhs/HaloWarsiOS) | Halo Wars | 29.1–30.0 FPS in menus and the opening film and 29.2 at the start of the first mission, in an 89-second first launch; the game's cap is 30 | Direct Metal | Start of the campaign on the phone; all 15 missions and 6 skirmish maps played by script on a Mac without a crash; shaders built before the game starts |

### [HaloWarsiOS](https://github.com/ibuhs/HaloWarsiOS)

Halo Wars, Ensemble Studios' 2009 real-time strategy game. A first launch of 89 seconds on a hot iPhone Duo went through the menus and the opening film at 29.1 to 30.0 FPS and reached the start of the first mission at 29.2, with the GPU at most 27% busy and 1.3 GB of memory in use. On a Mac a script opened all 15 campaign missions and 6 skirmish maps against the computer with the engine's own commands and the menus, and played each for about two minutes without a crash. The port lists twenty small functions that only tables of virtual functions reach and gives one jump table its true length. The recorded shaders are built behind a progress screen at launch.

## How the ports work

```mermaid
flowchart LR
    A[Xbox 360 executable<br/>PowerPC] -->|ReXGlue codegen| B[C++ source]
    B -->|clang, ARM64| C[Native game code]
    C --> D[ReXGlue runtime<br/>kernel, XAM, files, audio, input]
    C --> E[Xenos GPU translation]
    E -->|Metal, directly or through Vulkan| F[iPhone GPU]
```

| Layer | Approach |
| --- | --- |
| CPU | Recompiled ahead of time to native ARM64. Nothing is interpreted or JIT-compiled. |
| GPU | Xbox 360 graphics commands and shaders are translated at run time, either directly to Metal or to Vulkan running on MoltenVK. |
| System | Reimplemented. ReXGlue provides the Xbox kernel, XAM, file system, audio and input. |

## Shared features

- Touch controls with a draggable layout, hidden automatically when a gamepad connects
- A performance HUD showing FPS, CPU, GPU, RAM and the phone's thermal state
- Fit and Fill display modes
- A paced RemoteIO audio driver
- Disc verification that pins each game to a known revision before anything is built

## Legal

The games are the property of their respective owners. These projects are not affiliated with or endorsed by them, ship none of their code or assets, and require discs you own.
