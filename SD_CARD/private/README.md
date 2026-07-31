# 🔓 private/ — Exploit Files (SD Card)

This folder is used for the **LetterBomb exploit** — the recommended way to install the Homebrew Channel on a stock Wii running firmware 4.3.

## What Goes Here

### For LetterBomb (Wii 4.3):
1. Go to **https://please.hackmii.com/**
2. Enter your Wii's MAC address and select region
3. Download the zip and extract it
4. Place the `private/` folder contents here (it goes to `SD:/private/wii/title/`)
5. Also place `boot.elf` in the root of your SD card

The full SD card root should look like:
```
SD:/
├── boot.elf          ← HackMii installer
├── private/
│   └── wii/
│       └── title/
│           └── ...   ← LetterBomb exploit files
└── apps/
    └── ...
```

## Alternative Exploits

| Exploit | Firmware | Method |
|---------|----------|--------|
| **LetterBomb** | 4.3 | Wii Message Board |
| **str2hax** | Any | Internet settings DNS trick |
| **FlashHax** | Any | Internet Channel |
| **BlueBomb** | Any | Bluetooth (Wii mini) |

> 📖 See the full guide: [antonretro.com/guides/homebrew-channel](https://www.antonretro.com/guides/homebrew-channel)
