<div align="center">

# Native iOS Ports

**Xbox 360 games recompiled to native ARM64 and running on an iPhone.**

![Platform](https://img.shields.io/badge/platform-iOS-black)
![CPU](https://img.shields.io/badge/CPU-native%20ARM64-blue)
![Method](https://img.shields.io/badge/method-static%20recompilation-purple)
![Games](https://img.shields.io/badge/games-3-brightgreen)

</div>

This is the index of my static recompilation projects. Each game's PowerPC code is translated to C++ ahead of time with [ReXGlue](https://github.com/rexglue/rexglue-sdk) and compiled for the phone, so no CPU is emulated at run time. Every project has its own repository with the build recipe, app shell, runtime patches and technical notes.

None of the repositories contain game code or assets. Each one needs your own disc image and your own iOS signing.

## Games

| Project | Game | Frame rate on an iPhone Duo | Graphics path | State |
| --- | --- | --- | --- | --- |
| [**RivalsiOS**](https://github.com/ibuhs/RivalsiOS) | Need for Speed Rivals | About 30 FPS, the game's cap | Direct Metal | Open world playable |
| [**MVC3**](https://github.com/ibuhs/MVC3) | Marvel vs. Capcom 3: Fate of Two Worlds | 60 FPS in matches | Vulkan on Metal | Matches playable |
| [**CryiOS**](https://github.com/ibuhs/CryiOS) | Crysis 3 | About 28 FPS warm, 14–26 FPS hot under Vulkan; not yet measured with Metal | Direct Metal, with Vulkan as fallback | Campaign playable |

### [RivalsiOS](https://github.com/ibuhs/RivalsiOS)

Need for Speed Rivals, built from four executables that the runtime loads as native modules. It is the first of these ports to render straight to Metal, using the [XeniOS](https://github.com/xenios-jp/XeniOS) renderer packaged as a ReXGlue graphics driver. That change took gameplay from 6–16 FPS under Vulkan to about 30 FPS.

### [MVC3](https://github.com/ibuhs/MVC3)

Marvel vs. Capcom 3 at a full 60 FPS in matches. The game needed no title-specific fixes to boot; the one runtime change made for it removes shader compilation stutter and applies to any game.

### [CryiOS](https://github.com/ibuhs/CryiOS)

Crysis 3, with the campaign loading and playable. It now bundles the same direct Metal driver as RivalsiOS, checked on macOS and awaiting measurements on the phone. The notes cover the HDR lighting fix, the work that halved CPU use, and where the remaining GPU time goes.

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
