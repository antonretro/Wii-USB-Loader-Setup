# 💾 USB Drive — Anton Retro Wii Game Library

> 📺 Follow the full video: [Ultimate USB Loader GX Guide — Anton Retro](https://www.youtube.com/watch?v=UPBXGk_A5fQ)

Copy the **contents of this folder** to the **root of your USB drive** (FAT32 formatted).

> ⚠️ Plug your USB drive into the **bottom USB port** on the back of the Wii (`[11:10]` in the video).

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
    ├── nes/
    ├── snes/
    ├── n64/
    ├── gba/
    ├── gbc/
    ├── genesis/
    ├── nds/
    └── psx/
```

## ⚠️ USB Drive Requirements

| Requirement | Details |
|-------------|---------|
| **Format** | FAT32 (required) |
| **Partition** | Primary, MBR (not GPT) |
| **Port** | **Bottom** USB port on the Wii |
| **Files > 4GB** | Split using Wii Backup Manager (see FAQ at `[16:28]` in video) |

## 🔧 How to Format FAT32

On Windows, drives over 32GB need a special tool:
- **Rufus** (free): https://rufus.ie — select FAT32, MBR

## 🎮 Adding Wii Games

Use **Wii Backup Manager** (Windows) to convert ISOs to WBFS — `[07:24]` in the video:
- https://wii.hbc.to/wbm

Folder format: `wbfs/Game Title [GAMEID]/GAMEID.wbfs`
Example: `wbfs/Super Mario Galaxy [RMGE01]/RMGE01.wbfs`

## 🟣 Adding GameCube Games

Folder format: `games/Game Title [GAMEID]/game.iso` — `[09:32]` in the video
Example: `games/Super Smash Bros Melee [GALE01]/game.iso`

## 🔍 Finding Game IDs

- **GameTDB:** https://www.gametdb.com
