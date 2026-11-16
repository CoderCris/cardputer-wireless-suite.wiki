# Cardputer Wireless Suite

An open-source **security multitool firmware** for the **M5Stack Cardputer V1**
(ESP32-S3, StampS3 module), built with PlatformIO for defensive and educational
use, plus the low-level hardware notes gathered along the way. Several facts here
correct what is commonly repeated online (PSRAM, partition table, pin sharing),
so every claim says **where it comes from**.

**Project status (2026-11-16):** early. The terminal is verified on hardware; the
MicroSD logger and the first piece of the Wi-Fi sniffer compile but are not yet
verified on a device. See the [[Roadmap]] for what exists, what is next and how
to help.

The firmware is released under the MIT license.

> **Scope: Cardputer V1 only.** The Cardputer ADV uses a different keyboard
> (I2C) and adds an internal I2C bus; pins here do not carry over.

## Provenance tags

Every fact is tagged with how it was established:

| Tag | Meaning |
|-----|---------|
| **[HW]** | Observed on a real Cardputer V1 |
| **[SRC]** | Read from the installed library / framework source (versions below) |
| **[SPEC]** | From a datasheet, chip naming or vendor spec, not yet observed |

If you observe something that contradicts a **[SRC]** or **[SPEC]** fact,
hardware wins — please open an issue.

Source versions read: M5Cardputer 1.1.1, M5Unified 0.2.21, M5GFX 0.2.28,
Arduino-ESP32 core bundling ESP-IDF 4.4 (PlatformIO `espressif32`).

## Pages

| Page | What it covers |
|------|----------------|
| [[Roadmap]] | Tools, platform layers, their technical dependencies and current status |
| [[Hardware Overview]] | Chip, flash, PSRAM, power, full pinout |
| [[SPI: Pads, Buses and Controllers|SPI-Pads-Buses-Controllers]] | Display and SD card: who uses which SPI controller, and why they don't conflict |
| [[Keyboard Matrix]] | How the 56-key matrix is scanned, pin by pin, and driver pitfalls |
| [[PlatformIO Setup]] | Working `platformio.ini`, the 16 MB partition boot loop, USB-CDC |
| [[Open Questions]] | Things not yet verified |

## Key findings

1. **No PSRAM.** The chip is an ESP32-S3**FN8** (8 MB flash, no PSRAM). Many
   sources claim "8 MB PSRAM" — that is the flash. **[HW]**
2. **Use an 8 MB partition table.** `default_16MB.csv` compiles fine but puts the
   device in a silent reboot loop (~40 resets/s, black screen). **[HW]**
3. **Display and SD card share no pins.** The often-cited "GPIO12 conflict"
   comes from a wrong pin table. **[SRC]**
4. **No IR receiver on GPIO46.** GPIO46 is the microphone data line; the only IR
   part is the transmitter on GPIO44. **[SRC]**
