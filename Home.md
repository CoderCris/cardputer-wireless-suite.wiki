# Cardputer V1 — low-level notes

Hardware and firmware notes for the **M5Stack Cardputer V1** (ESP32-S3, StampS3
module), collected while learning to program it from scratch with PlatformIO.
Several facts here correct what is commonly repeated online (PSRAM, partition
table, pin sharing), so every claim says **where it comes from**.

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
