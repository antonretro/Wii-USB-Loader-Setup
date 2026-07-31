# 📱 apps/ — Homebrew Apps (SD Card)

Place each app in its **own subfolder** here. Each app needs at minimum a `boot.dol` and `meta.xml`.

> 📺 Follow along: [Ultimate USB Loader GX Guide — Anton Retro](https://www.youtube.com/watch?v=UPBXGk_A5fQ)

## Apps in This Folder

### ⚙️ d2x_cIOS_Installer/ — ⚠️ RUN THIS FIRST
**Install this BEFORE everything else!** Installs custom IOS to slots 249, 250, and 251 which allow USB game loading.
- **Download:** https://oscwii.org/library/app/d2x-cios-installer
- **Settings to use (as shown in the video):**
  | Slot | Base IOS | Version |
  |------|----------|---------|
  | 249 | 57 | v31776 |
  | 250 | 56 | v5661 |
  | 251 | 38 | v4123 |

### 🎮 USB_Loader_GX/
The main Wii game launcher. Loads Wii games from USB, downloads box art, manages NAND.
- **Download:** https://sourceforge.net/projects/usbloadergx/
- Plug USB drive into the **bottom** port of the Wii

### 🟣 Nintendont/
Loads GameCube ISOs directly from USB or SD.
- **Download:** https://github.com/FIX94/Nintendont/releases
- Put GameCube ISOs in `USB_DRIVE/games/GameName [GAMEID]/game.iso`

### 🛠️ Multi_Mod_Manager/
Installs the **USB Loader GX channel WAD** so you can launch it directly from the Wii system menu (no Homebrew Channel needed).
- **Download:** https://oscwii.org/library/app/multi-mod-manager
- After installing, go to: `WAD Manager` → install `USB Loader GX.wad` from `SD:/wad/channels/`

### 📦 WAD_Manager/
Install `.wad` files — channels, IOS patches, WiiWare titles.
- **Download:** https://oscwii.org/library/app/wad-manager

### 🛡️ Priiloader/
Installs before the Wii system menu — protects against bricks and adds hacks.
- **Download:** https://oscwii.org/library/app/priiloader
- Recommended hacks: `Block Disc Updates`, `Remove NoCopy Save File Protection`

### 💾 BootMii/
Backs up and restores your Wii's NAND. **Do this before anything else!**
- Installed via the Homebrew Channel installer
- Back up to SD card at `SD:/bootmii/`
