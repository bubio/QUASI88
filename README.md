# QUASI88

<p align="center">
  <img src="AppIcon.png" alt="QUASI88" width="128" height="128">
</p>

QUASI88 is a PC-8801 emulator originally created by Showzoh Fukunaga. This version is a multi-platform port based on SDL2, providing a modern experience across macOS, Windows, and Linux.

> **Maintenance mode:** This project is no longer under active development. Bug fixes and compatibility updates may still be made, but new features are not planned. Issues and pull requests may be reviewed slowly.

<p align="center">
  <img src="https://img.shields.io/badge/status-maintenance%20mode-yellow" alt="Maintenance Mode">
  <a href="https://github.com/bubio/QUASI88/releases/latest">
    <img src="https://img.shields.io/github/v/release/bubio/QUASI88" alt="Latest Release">
  </a>
  <a href="https://github.com/bubio/QUASI88/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/bubio/QUASI88" alt="License">
  </a>
  <a href="https://github.com/bubio/QUASI88/releases/latest">
    <img src="https://img.shields.io/github/downloads/bubio/QUASI88/total.svg" alt="Downloads">
  </a>
</p>

QUASI88 allows you to run software for the classic Japanese 8-bit computer on modern systems. It emulates hardware equivalent to the PC-8801mkIISR, including sound (with fmgen), graphics, and peripherals.

<p align="center">
  <img src="doc/screenshot.png" alt="QUASI88 Screenshot">
</p>

## Features

QUASI88 emulates various components of the PC-8801:

*   **Z80 CPU**: Both main and sub CPUs.
*   **Memory**: PC-8801mkIISR equivalent, extended RAM, dictionary ROM.
*   **Display**: Text VRAM, VRAM, palette, ALU. Supports 640x200 (8 colors) and 640x400 (monochrome) modes.
*   **Kanji ROM**: Level 1 and Level 2 Kanji ROM.
*   **FDC/FDD**: Supports D88 format disk images.
*   **Input**: Keyboard, Mouse, Joystick.
*   **Sound**: YM2203, YM2608, BEEP sound. Utilizes MAME/XMAME sound drivers and fmgen.
*   **Tape**: Load/save functionality (CMT/T88 format).
*   **Others**: Printer (output to file), RS232C (file input/output), PCG-8100.

## Supported Platforms

*   **macOS**: Apple Silicon and Intel, macOS 13.0 or later. Standalone `.zip` packages.
*   **Windows**: x64, x86, and ARM64. Portable `.zip` packages.
*   **Linux**: x86_64 and arm64. **AppImage** (Standalone), `.deb`, and `.rpm`.
*   **Raspberry Pi**: armhf (32-bit) `.deb` packages.

## Getting Started

### Installation (Pre-built Releases)

Download the latest version for your platform from the [Releases](https://github.com/bubio/QUASI88/releases) page.

*   **Windows**: Just extract the `.zip` file and double-click **`QUASI88.exe`**. No installation or command line required!
*   **macOS**: Extract the `.zip` file and copy `QUASI88.app` to your Applications folder. Releases up to `v0.7.4-refresh` provide a universal `QUASI88_macOS.zip`; later releases provide `QUASI88_macOS_apple_silicon.zip` and `QUASI88_macOS_intel.zip`.
*   **Linux**: 
    *   **AppImage**: Make the `.AppImage` file executable (`chmod +x`) and run it.
    *   **DEB/RPM**: Use your package manager (e.g., `sudo apt install ./QUASI88_Linux_x86_64.deb`).

### Building from Source

QUASI88 uses CMake for its build system.

**Prerequisites:**
*   **CMake** (version 3.20 or later) and a C/C++ compiler
*   **SDL2 development library** (Linux only; on macOS and Windows, CMake downloads and builds SDL2 automatically)

**Install Dependencies:**
*   **macOS**: `xcode-select --install` and `brew install cmake`
*   **Linux** (Debian/Ubuntu): `sudo apt install build-essential cmake libsdl2-dev`
*   **Windows**: Visual Studio 2022 with the "Desktop development with C++" workload, and CMake

**Build Commands:**
```bash
git clone https://github.com/bubio/QUASI88.git
cd QUASI88
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
cmake --install build --prefix dist
```

The result is `dist/QUASI88.app` on macOS, `dist/bin/QUASI88` on Linux, and `dist/bin/QUASI88.exe` (with `SDL2.dll`) on Windows.

## Usage

### ROM Images

QUASI88 requires PC-8801 BIOS ROM images (e.g., `N88.ROM`, `N88SUB.ROM`) to function. Place them in the default ROM directory for your platform. Refer to `doc/manual.txt` for a full list of required files.

### Default Directories

| Platform | BIOS ROMs (`ROM_DIR`) | Config Files (`G_CFG_DIR`) | Disk Images (`DISK_DIR`) |
| :--- | :--- | :--- | :--- |
| **macOS** | `~/Library/Application Support/quasi88/rom/` | `~/Library/Application Support/quasi88/` | `~/` |
| **Linux** | `~/.local/share/quasi88/rom/` | `~/.config/quasi88/` | `~/` |
| **Windows** | `.\ROM\` (relative to EXE) | `.\` (relative to EXE) | `.\DISK\` |

On Windows, create the `ROM` and `DISK` folders yourself; they are not included in the `.zip`.

The documents in `doc/` are in Japanese and come from the original QUASI88, so the default directories they describe differ from the table above.

### Key Operations

*   **F12**: Enter **Menu Mode** (Settings, Disk management, etc.)
*   **F11**: Toggle toolbar and status display.
*   **STOP**: `Pause` / `ScrollLock`
*   **HOME CLR**: `Home`
*   **HELP**: `End`

## Troubleshooting

If you encounter issues, please check the [FAQ](doc/faq.txt) or the [Manual](doc/manual.txt). Common issues include:
*   **Missing ROMs**: Ensure BIOS files are in the correct directory.
*   **macOS Permissions**: Since the app is not notarized by Apple, you may need to run `xattr -cr /Applications/QUASI88.app` if macOS prevents it from opening.
*   **Windows `VCRUNTIME140.dll` not found**: Install the [Visual C++ Redistributable](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist).

## License

This project is distributed under the terms of its original license (Revised BSD-style). See the `LICENSE` file for details. It incorporates code from MAME/XMAME and fmgen, which are covered by their own licenses (see `src/snddrv/`), and uses SDL2 (Zlib).

## Acknowledgements

Original creator: **Showzoh Fukunaga**.
Special thanks to the contributors of SDL2, MAME, and fmgen.

