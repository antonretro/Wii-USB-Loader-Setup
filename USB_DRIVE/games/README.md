# 🟣 games/ — GameCube Games (Nintendont)

This folder holds your **GameCube game backups**, loaded by **Nintendont**.

## 📁 Folder Naming Format

```
games/
└── Game Title [GAMEID]/
    └── game.iso
```

**Examples:**
```
games/
├── Super Smash Bros Melee [GALE01]/
│   └── game.iso
├── The Legend of Zelda Wind Waker [GZLE01]/
│   └── game.iso
└── Mario Kart Double Dash [GM4E01]/
    └── game.iso
```

## 🔧 Setting Up Nintendont

1. Copy `Nintendont/` to `SD:/apps/Nintendont/`
2. Launch **Nintendont** from the Homebrew Channel
3. Select USB as your device
4. Browse and launch your games

## 💡 Nintendont Features

- **Memory Card emulation** — saves to a virtual memory card file
- **Widescreen patch** — forces 16:9 on supported games
- **Force progressive scan** — 480p for supported games
- **USB/Bluetooth controller** — use GameCube controller adapters or classic controllers
- **Cheats support** — place `.gct` cheat files in `SD:/codes/`

## 🔍 Finding Game IDs

GameCube Game IDs are 6 characters: `GALE01` = Super Smash Bros Melee (USA)
- **GameTDB:** https://www.gametdb.com/?console=GC

## 📀 Supported Formats

- `.iso` — standard disc image ✅
- `.gcz` — compressed GCZ format ✅ (saves space)
- Multi-disc games: `game.iso` + `game2.iso` in same folder
