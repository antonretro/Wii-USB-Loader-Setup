# 📱 apps/ — Homebrew Apps (SD Card)

Place each app in its **own subfolder** here. Each app needs at minimum a `boot.dol` and `meta.xml`.

## Apps in This Folder

### 🎮 USB_Loader_GX/
The main Wii game launcher. Load Wii games from your USB drive.
- **Download:** https://sourceforge.net/projects/usbloadergx/
- Requires: cIOS 249/250 installed first

### 🟣 Nintendont/
Loads GameCube games from USB or SD.
- **Download:** https://github.com/FIX94/Nintendont/releases
- Put GameCube ISOs in `USB_DRIVE/games/GameName [GAMEID]/game.iso`

### ⚙️ d2x_cIOS_Installer/
**Install this FIRST before USB Loader GX!** Installs custom IOS slots 249 and 250 which allow USB loading.
- **Download:** https://oscwii.org/library/app/d2x-cios-installer
- Select: base IOS 56 → slot 249, base IOS 57 → slot 250

### 📦 WAD_Manager/
Install `.wad` files — channels, IOS patches, Virtual Console titles.
- **Download:** https://oscwii.org/library/app/wad-manager

### 🛡️ Priiloader/
Installs before the Wii system menu — protects against bricks and adds hacks.
- **Download:** https://oscwii.org/library/app/priiloader
- Recommended hacks: `Block Disc Updates`, `Remove NoCopy Save File Protection`

### 💾 BootMii/
Backs up and restores your Wii's NAND. **Do this before anything else!**
- Installed via the Homebrew Channel installer
- Back up to SD card at `SD:/bootmii/`
