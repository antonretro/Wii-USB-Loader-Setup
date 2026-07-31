# 📂 SD Card — Anton Retro Wii Mod Setup

> 📺 Follow the full video: [Ultimate USB Loader GX Guide — Anton Retro](https://www.youtube.com/watch?v=UPBXGk_A5fQ)

Copy the **contents of this folder** to the **root of your SD card** (`[03:32]` in the video).

## 📁 Folder Structure

```
SD Card Root (/)
├── apps/
│   ├── USB_Loader_GX/       ← Main Wii game launcher
│   ├── Nintendont/           ← GameCube game loader
│   ├── d2x_cIOS_Installer/   ← REQUIRED: Install this FIRST!
│   ├── Multi_Mod_Manager/    ← Installs USB Loader GX as a Wii channel
│   ├── WAD_Manager/          ← Install WAD files (WiiWare, channels)
│   ├── Priiloader/           ← Boot protection & hacks
│   └── BootMii/              ← NAND backup — do this before everything!
└── wad/
    ├── cIOS/                 ← d2x cIOS WADs (slots 249, 250, 251)
    └── channels/             ← USB Loader GX channel WAD + others
```

## ⚠️ Installation Order (IMPORTANT — follow the video!)

| Step | App | Video Timestamp |
|------|-----|----------------|
| 1 | Install Homebrew Channel (exploit your Wii first) | `[00:07]` |
| 2 | Run **BootMii** — back up your NAND! | Before anything |
| 3 | Run **d2x cIOS Installer** — install slots 249, 250, 251 | `[04:32]` |
| 4 | Launch **USB Loader GX** — plug USB into bottom port | `[11:10]` |
| 5 | Use **Multi Mod Manager** to install USB Loader GX channel | `[13:17]` |
| 6 | (Optional) Dump NAND and install WiiWare via USB Loader GX | `[14:52]` |

## 📥 What to Download

See the [apps/README.md](apps/README.md) for all download links.
