# Open Questions

Not verified yet. Each entry says what is known and how to settle it.

| Question | What is known | How to settle it |
|----------|---------------|------------------|
| Is there an IR **receiver**? | Only an IR transmitter appears in code (GPIO44, example `ir_nec.ino`). GPIO46, often listed as "IR RX", is the microphone data line in M5Unified | Official schematic |
| Which 3→8 decoder drives the keyboard? | Behaviour matches the 74HC138 family | Official schematic |
| Why does the keyboard not ghost? | No ghost keys observed in two rectangles **[HW]**. Either per-key diodes or push-pull decoder outputs masking the ghost path | Official schematic |
| Does reading the display over 3-wire SPI work? | M5GFX declares it readable | `readPixel()` returns what was drawn |
| Does the SD card mount at 25 MHz on GP-SPI2 with the display active on GP-SPI3? | Expected from the code | Flash the SD example |
| Is the boot-mode procedure exactly BOOT + RESET? | Generic ESP32-S3 procedure | Try it / M5Stack docs |

Found an answer? Open an issue with what you observed and on which unit.
