# Clauder V2

Clauder V2 runs your own copy of an Xbox Series game natively on a Windows PC.
It is a compatibility layer: it loads the game's executable from your dump,
provides the console system calls it needs, and translates its graphics and
shaders to Direct3D 12 on your graphics card.

**No game files are included.** You need your own dump of the game. This
project is not affiliated with or endorsed by the game's developer or
publisher, Microsoft, NVIDIA, AMD or Intel.

## Play (no build needed)

The folder [`ClauderV2`](ClauderV2) holds the program, ready to run.

1. Download this repository (**Code > Download ZIP**) and unpack it somewhere
   you can write to. Do not run it from inside the zip.
2. Open the `ClauderV2` folder and read
   [`START-HERE.txt`](ClauderV2/START-HERE.txt).
3. NVIDIA cards: double-click `Clauder-nvidia-setup.cmd` once and answer Yes
   when Windows asks.
4. Double-click `Clauder.cmd`. The first start asks for your game (a window
   opens: pick `game_scarlett_master.exe` in your dump) and offers to download
   Microsoft's Direct3D 12 runtime. Both are remembered.
5. In the game, **F10** (or F1) opens the settings menu. Pick a preset on its
   first page.

You only need the `ClauderV2` folder to play; the rest of this repository is
the source it was built from.

### What you need

- Windows 10 or 11, 64-bit, and a processor with AVX2
- A recent Direct3D 12 graphics card. NVIDIA RTX is the only kind tested; an
  RTX 4070 with 12 GB is the reference card.
- Your own dump of the game, with `game_scarlett_master.exe` in its folder
- An internet connection at the first start (one download from Microsoft)
- Free space on the Windows drive: the shader and data caches in
  `%LOCALAPPDATA%\larp` grow to tens of GB with play

### What is not included

These belong to other companies and are not in this repository:

| File | What for | How you get it |
|---|---|---|
| Microsoft's Direct3D 12 runtime (`D3D12Core.dll`) | Required | The first start downloads it from Microsoft after asking |
| NVIDIA's `nvngx_dlss.dll` | Optional: DLSS in presets 1 to 8 | Put it beside `larp.exe` |
| `SDL3.dll` | Optional: DualShock 4 and DualSense pads | Put it beside `larp.exe` |

### Presets

| # | Preset |
|---|---|
| 1 | Ultra (best looking) |
| 2 | Ultra Native |
| 3 | Maxed |
| 4 | High |
| 5 | Performance |
| 6 | Ultra 4K 16:9 |
| 7 | 1440p High Quality |
| 8 | Series S |
| 9 | Console: Series X |
| 10 | Console: Series S |
| 11 | Low End |

`Clauder.cmd --preset 9` starts with one; `Clauder.cmd --check` lists each with
its output and render size.

### Keys

| Key | Action |
|---|---|
| F10 (or F1) | Settings menu |
| F9 | Show or hide the performance panel |
| F5 | Next page of the performance panel |
| F6 | Frame-rate counter |
| F11 | Save a screenshot to `pictures\` beside `larp.exe` |
| F2 | Free the mouse pointer, or take it back |
| Alt+Enter | Borderless full screen on or off |

Keyboard and mouse or a controller: the last device you used drives the game.
The full layout is in [docs/KEYS.md](docs/KEYS.md).

### Settings, saves and logs

| Where | Contents |
|---|---|
| `%LOCALAPPDATA%\larp\data\` | Settings and game saves |
| `%LOCALAPPDATA%\larp\cache\` | Shader, pipeline and data caches (safe to delete; made again, slowly) |
| Beside `larp.exe` | `larp-run.log` (the last run), `clauder-perf.txt` |

When asking for help, attach `larp-run.log` and `clauder-perf.txt`.
Troubleshooting is in [`START-HERE.txt`](ClauderV2/START-HERE.txt).

## Build from source

You need:

- Rust. The exact version is pinned in [`rust-toolchain.toml`](rust-toolchain.toml);
  `rustup` installs it on the first build.
- A C++17 compiler: Visual Studio 2022 or its Build Tools, with the
  "Desktop development with C++" workload
- `dxc`, the DirectX shader compiler. The build uses the one the `DXC`
  environment variable names, else the newest one in the Windows SDK, else
  `dxc` on the `PATH`.

```powershell
cargo build --release -p larp
```

The program is `target\release\larp.exe`. The name stays `larp.exe`: the NVIDIA
driver profile and the driver's shader cache are keyed to it. The `Clauder.cmd`
in this folder starts that build when there is one, else the ready-made one in
`ClauderV2`.

To make the `ClauderV2` folder again from your build (no debug symbols, none of
your folder names inside the program):

```powershell
powershell -ExecutionPolicy Bypass -File scripts\make-release.ps1
```

It writes `dist\ClauderV2` and `dist\ClauderV2.zip`.

How the layer works, every environment switch and the debugging tools are in
[docs/ENGINEERING.md](docs/ENGINEERING.md).

## Credits and license

See [CREDITS.md](CREDITS.md).

Clauder V2 is free software under the GNU General Public License, version 3
or later: see [LICENSE](LICENSE). Copyright and third-party notices are in
[LICENSES/](LICENSES/NOTICE.md).
