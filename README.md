# PS2 MOBILE

A Persian-branded Android PlayStation 2 emulator project.

## Emulator foundation

The Android app is based on [Ametrine](https://github.com/kiraponz/Ametrine), an open-source Android frontend integrated with the ARMSX2 PS2 emulation core. This provides a real emulation foundation rather than a mock game launcher.

Inherited capabilities include:
- Game-folder library and supported disc-image scanning
- BIOS management (bring your own legally dumped PS2 BIOS)
- Touch controls and physical controller support
- Save states and memory-card management
- Graphics, audio and performance settings

## Build

The **Build PS2 MOBILE APK** GitHub Actions workflow checks out the upstream source and submodules, prepares the native ARMSX2 core, applies the PS2 MOBILE app ID/name, builds a debug APK and publishes it as an artifact.

Open **Actions → Build PS2 MOBILE APK → latest successful run → Artifacts → PS2-MOBILE-debug-apk**.

## Device and legal notes

- The upstream project currently targets Android 10+ and arm64-v8a.
- Game compatibility and speed vary by title and device.
- No commercial games or PlayStation 2 BIOS files are included. Import a BIOS dumped from a console you own and use game images you are legally entitled to use.
- PS2 MOBILE is unofficial and is not affiliated with Sony Interactive Entertainment, PCSX2 or ARMSX2.
- Ametrine and ARMSX2 are GPL-3.0-or-later projects. Preserve license notices and provide corresponding source when distributing modified builds.
