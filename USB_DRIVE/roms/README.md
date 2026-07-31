# 🕹️ roms/ — Emulator ROMs (RetroArch / Wii Emulators)

This folder holds ROM files for emulators running on your Wii. Use **RetroArch Wii** or standalone emulators launched from the Homebrew Channel.

## 📁 Console Folders

| Folder | Console | Formats |
|--------|---------|---------|
| `nes/` | Nintendo Entertainment System | `.nes` |
| `snes/` | Super Nintendo | `.sfc` `.smc` |
| `n64/` | Nintendo 64 | `.z64` `.n64` `.v64` |
| `gba/` | Game Boy Advance | `.gba` |
| `gbc/` | Game Boy Color | `.gbc` `.gb` |
| `genesis/` | Sega Genesis / Mega Drive | `.md` `.gen` `.bin` |
| `nds/` | Nintendo DS | `.nds` |
| `psx/` | PlayStation 1 | `.bin` + `.cue` |

## 🔧 Recommended Emulators (via Homebrew Channel)

| Emulator | Console | Download |
|----------|---------|---------|
| **RetroArch Wii** | All of the above | https://www.retroarch.com/index.php?page=platforms |
| **FCE Ultra GX** | NES | https://github.com/dborth/fceux |
| **Snes9x GX** | SNES | https://github.com/dborth/snes9xgx |
| **Not64** | N64 | https://github.com/extremscorner/not64 |
| **Visual Boy Advance GX** | GBA/GBC | https://github.com/dborth/vbagx |
| **Genesis Plus GX** | Sega Genesis | https://github.com/ekeeke/Genesis-Plus-GX |

## 💡 Tips

- RetroArch can handle most systems from a single app
- Configure RetroArch to scan `USB:/roms/` for your library
- N64 performance on Wii is limited — simpler games run best
- For PSX, you'll also need a `bios/` folder with `SCPH1001.BIN`
