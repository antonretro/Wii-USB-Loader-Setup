# 📦 wad/ — WAD Files (SD Card)

WAD files are installable packages for the Wii — channels, IOS patches, WiiWare titles, and more.

> 📺 See the WiiWare & NAND section: [Anton Retro's Guide at 14:52](https://www.youtube.com/watch?v=UPBXGk_A5fQ&t=892)

## Subfolders

### ⚙️ cIOS/
Place your **d2x cIOS WAD files** here. These are the custom IOS patches required for USB loading.

The d2x cIOS Installer fetches them automatically from Nintendo's servers. Install in this order:

| Install Slot | Base IOS | What it enables |
|---|---|---|
| **249** | 57 | Wii game loading (primary) |
| **250** | 56 | Wii game loading (secondary) |
| **251** | 38 | WiiWare & older IOS support |

### 📺 channels/
Place **channel WAD files** here to install them via Multi Mod Manager or WAD Manager.

Recommended channel WADs:
| WAD | Description |
|-----|-------------|
| `USB_Loader_GX.wad` | Launch USB Loader GX straight from the Wii home menu |
| `WiiMC.wad` | Media player channel (optional) |

> 💡 Use **Multi Mod Manager** (`SD:/apps/Multi_Mod_Manager/`) to install channel WADs from this folder.

## 🎮 WiiWare & NAND Emulation (Advanced)

To play WiiWare titles from USB:

1. In **USB Loader GX**, go to **Settings → NAND Settings**
2. Select **Dump NAND** → saves to your SD card
3. Use **WAD Manager** to install WiiWare `.wad` files to your USB drive's emulated NAND
4. Launch WiiWare titles from USB Loader GX like any other game

> ⚠️ Always back up your real NAND with **BootMii** before doing any NAND emulation.

## ⚠️ Safety Warning
Only install WADs you trust. Incorrect WADs can brick your Wii. Always have a BootMii NAND backup first!
