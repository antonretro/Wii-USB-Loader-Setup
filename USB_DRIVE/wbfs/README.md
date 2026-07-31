# 🎮 wbfs/ — Wii Games

> 📖 Guide: [Setup USB Loader GX](https://www.antonretro.com/guides/usb-loader-gx)

This folder holds your **Wii game backups** in WBFS format, loaded by **USB Loader GX**.

## 📁 Folder Naming Format

Each game needs its **own subfolder** named exactly like this:

```
wbfs/
└── Game Title [GAMEID]/
    └── GAMEID.wbfs
```

**Examples:**
```
wbfs/
├── Super Mario Galaxy [RMGE01]/
│   └── RMGE01.wbfs
├── The Legend of Zelda Twilight Princess [RZDE01]/
│   └── RZDE01.wbfs
└── Mario Kart Wii [RMCE01]/
    └── RMCE01.wbfs
```

## 🔧 Converting ISOs to WBFS

Use **Wii Backup Manager** on Windows:
1. Download: https://wii.hbc.to/wbm
2. Add your ISO files
3. Export to WBFS format into this folder

## 🔍 Finding Game IDs

- **Wiird:** https://wiird.com
- **GameTDB:** https://www.gametdb.com
- The Game ID is the 4–6 character code on the disc (e.g. `RMGE01` = Mario Galaxy USA)

## 💡 Tips

- USB Loader GX automatically scans this folder on startup
- Box art downloads automatically in USB Loader GX settings
- Multi-disc games: place both discs in the same folder as `GAMEID.wbfs` and `GAMEID_2.wbfs`
