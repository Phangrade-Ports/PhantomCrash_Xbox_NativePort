# Phantom Crash (Xbox)

Native Windows port. Contains no game data — requires your own retail disc.

![2-Player Online (own screen per player)](docs/previews/gameplay.png)

### Gameplay vs Emulator

All 4 arenas by day and by night (8 scenes): the port, the Xbox emulator (XemuHelpers) replaying the same frame, and the amplified pixel difference (near-black means identical).

<a href="docs/previews/emulator-comparison.png"><img src="docs/previews/emulator-comparison.png" width="900" alt="Gameplay vs Emulator"></a>

## Status

| | |
| :--- | :--- |
| **Latest Release** | [`v0.5.25-preview`](https://github.com/Phangrade-Ports/PhantomCrash_Xbox_NativePort/releases/tag/v0.5.25-preview) |
| **Performance** | **30 FPS** (the game's native rate); frame-rate cap from 30 to 144 FPS or unlimited |
| **Online Multiplayer** | **2–4 players** — `COOP` → host a game, others pick it from the list |
| **Supported Discs** | **Europe (PAL)** Xbox disc (title ID `0x504C0001`) — see [Europe Baseline](docs/EUROPE_BASELINE.md). Other regions are not supported. |

## How to Play

1. Download the latest `PhantomCrash-<version>-windows-x64.zip` from [Releases](https://github.com/Phangrade-Ports/PhantomCrash_Xbox_NativePort/releases).
2. Extract it anywhere and run **`Start Game.bat`** (or `phantomcrash_port.exe --iso <image>`) with your retail **Phantom Crash (Europe)** disc image (trimmed XISO or full image).
3. The first start installs the game data from your disc once (about 3.5 GB), then play solo or host a co-op game from **`COOP`**.

## Features

- **Modern Rendering:** widescreen 3D with a 4:3 or widescreen HUD, plus optional dynamic lighting, SMAA and an "original softness" look.
- **Online Co-op:** 2–4 player matches; one player hosts from **`COOP`** and the others pick the game from a list. Everyone must run the same release.
- **Own Screen Online:** every player keeps their own full-screen view.
- **Controls & Mods:** keyboard, mouse and controller rebinding, plus JSON mods in `mods\`.
- **Optional Extras:** a S.L.A.I. content pack from your own European PS2 disc, a live RUMBLING battle, new CHIPs and cheats — all off by default.

## Links

[Releases](https://github.com/Phangrade-Ports/PhantomCrash_Xbox_NativePort/releases) · [Europe Baseline](docs/EUROPE_BASELINE.md) · [PortPipeline](https://github.com/GeneralAtrox/PortPipeline)

Code and documentation are [MIT-licensed](LICENSE) and contain no copyrighted game assets. Phantom Crash is a trademark of its respective owners; this project is unofficial and unaffiliated.
