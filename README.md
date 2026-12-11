<div align="center">

# Native iOS Ports

**Xbox 360 games recompiled to native ARM64 and running on an iPhone.**

![Platform](https://img.shields.io/badge/platform-iOS-black)
![CPU](https://img.shields.io/badge/CPU-native%20ARM64-blue)
![Method](https://img.shields.io/badge/method-static%20recompilation-purple)
![Games](https://img.shields.io/badge/games-9-brightgreen)

</div>

This is the index of my static recompilation projects. Each game's PowerPC code is translated to C++ ahead of time with [ReXGlue](https://github.com/rexglue/rexglue-sdk) and compiled for the phone, so no CPU is emulated at run time. Every project has its own repository with the build recipe, app shell, runtime patches and technical notes.

None of the repositories contain game code or assets. Each one needs your own disc image and your own iOS signing.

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

## Ports by other developers

Xbox 360 recompilations with iOS builds by [n-elnouby](https://github.com/n-elnouby). They are separate projects, not made or tested by me; see each repository for its own state and instructions. The iOS work is on each repository's `ios-port` branch.

| Project | Game | iOS guide |
| --- | --- | --- |
| [**LostOdysseyRecomp**](https://github.com/n-elnouby/LostOdysseyRecomp/tree/ios-port) | Lost Odyssey | [docs/IOS.md](https://github.com/n-elnouby/LostOdysseyRecomp/blob/ios-port/docs/IOS.md): iOS and macOS, including iCloud saves |
| [**re-bluedragon**](https://github.com/n-elnouby/re-bluedragon/tree/ios-port) | Blue Dragon | [docs/IOS.md](https://github.com/n-elnouby/re-bluedragon/blob/ios-port/docs/IOS.md): iOS and macOS, including iCloud saves |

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
