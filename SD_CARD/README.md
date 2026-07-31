# 📂 SD Card — Anton Retro Wii Mod Setup

> 📖 Full guide: [How to Homebrew Your Wii](https://www.antonretro.com/guides/homebrew-channel) | [Setup USB Loader GX](https://www.antonretro.com/guides/usb-loader-gx)

Copy the **contents of this folder** to the **root of your SD card**.

## 📁 Folder Structure

```
SD Card Root (/)
├── apps/
│   ├── USB_Loader_GX/       ← Main Wii game launcher
│   ├── Nintendont/           ← GameCube game loader
│   ├── d2x_cIOS_Installer/   ← REQUIRED: Install cIOS first!
│   ├── WAD_Manager/          ← Install WAD files (channels/IOS)
│   ├── Priiloader/           ← Boot protection & hacks
│   └── BootMii/              ← NAND backup tool (do this first!)
├── wad/
│   ├── cIOS/                 ← d2x cIOS WADs go here
│   └── channels/             ← Custom channel WADs
└── private/
    └── wii/title/            ← LetterBomb exploit files go here
```

## ⚠️ Installation Order (IMPORTANT!)

Follow this order exactly — skipping steps will cause issues:

1. **Run the Wii exploit** (LetterBomb or str2hax) to install Homebrew Channel
2. **Install BootMii** — back up your NAND immediately!
3. **Run d2x cIOS Installer** — installs IOS 249 & 250 (needed for USB)
4. **Install Priiloader** — protects against bricks
5. **Launch USB Loader GX** and configure your USB drive
6. **Launch Nintendont** for GameCube games

## 📥 What to Download

See the `DOWNLOADS/` folder in the root of this package for a full list of download links.
