# 💾 USB Drive — Anton Retro Wii Game Library

> 📖 Full guide: [Setup USB Loader GX — Anton Retro](https://www.antonretro.com/guides/usb-loader-gx)

Copy the **contents of this folder** to the **root of your USB drive** (must be FAT32 formatted).

## 📁 Folder Structure

```
USB Drive Root (/)
├── wbfs/              ← Wii games (.wbfs format)
│   └── Game Title [GAMEID]/
│       └── GAMEID.wbfs
│
├── games/             ← GameCube games (Nintendont)
│   └── Game Title [GAMEID]/
│       └── game.iso
│
└── roms/              ← Emulator ROMs (RetroArch / Wii emulators)
    ├── nes/           ← .nes files
    ├── snes/          ← .sfc / .smc files
    ├── n64/           ← .z64 / .n64 files
    ├── gba/           ← .gba files
    ├── gbc/           ← .gbc files
    ├── genesis/       ← .md / .gen files
    ├── nds/           ← .nds files
    └── psx/           ← .bin/.cue files
```

## ⚠️ USB Drive Requirements

| Requirement | Details |
|-------------|---------|
| **Format** | FAT32 (required for USB Loader GX) |
| **Partition** | Primary, MBR (not GPT) |
| **Port** | Use the **bottom** USB port on the Wii |
| **Speed** | USB 2.0 recommended (USB 3.0 drives work in USB 2.0 mode) |
| **Size** | Any size — 500GB+ recommended for a full library |

## 🔧 How to Format FAT32

On Windows, drives over 32GB need a special tool:
- **Rufus** (free): https://rufus.ie — select FAT32, MBR
- **guiformat**: http://ridgecrop.co.uk/guiformat.htm

## 🎮 Adding Games

### Wii Games (.wbfs)
Use **Wii Backup Manager** (Windows) to convert and copy ISOs to WBFS format:
- https://wii.hbc.to/wbm

Folder format: `wbfs/Game Title [GAMEID4]/GAMEID4.wbfs`
Example: `wbfs/Super Mario Galaxy [RMGE01]/RMGE01.wbfs`

### GameCube Games (Nintendont)
Folder format: `games/Game Title [GAMEID6]/game.iso`
Example: `games/Super Smash Bros Melee [GALE01]/game.iso`

### ROMs (RetroArch)
Just drop ROM files into the matching console folder — no special naming needed.
