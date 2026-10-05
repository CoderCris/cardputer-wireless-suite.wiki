# Hardware Overview

## SoC, memory and power

| Item | Value | Source |
|------|-------|--------|
| SoC | ESP32-S3, dual-core Xtensa LX7, Wi-Fi 802.11 b/g/n, Bluetooth 5 LE | **[SPEC]** |
| Chip variant | ESP32-S3**FN8**: `F` = flash in package, `8` = 8 MB; no `R` = no PSRAM | **[SPEC]** |
| Flash | 8 MB (`"maximum_size": 8388608` in PlatformIO's `boards/m5stack-stamps3.json`) | **[SRC]** |
| PSRAM | **None.** eFuse `PSRAM_CAP = None` (`espefuse.py summary`); with `-DBOARD_HAS_PSRAM` the core logs `PSRAM ID read error` at boot | **[HW]** |
| USB | Native ESP32-S3 USB (CDC + JTAG). No external USB-UART chip | **[SPEC]** |
| Battery | LiPo, voltage read through ADC1 on **GPIO10** with a 2:1 divider. No PMIC chip (M5Unified sets `pmic_adc` for this board, `utility/Power_Class.cpp`) | **[SRC]** |
| Internal I2C | **None** on V1 (M5Unified's internal I2C pin entry is `255`, `M5Unified.cpp`) | **[SRC]** |

Some documentation lists an AXP2101 power-management IC on an internal I2C bus.
The V1 library code does not use one.

## Pinout

### Display — ST7789V2, 240×135, SPI

Controller **GP-SPI3** (`SPI3_HOST`), chosen by M5GFX's board autodetection
(`M5GFX.cpp`). Write clock 40 MHz, read clock 16 MHz. **[SRC]** Drawing works
**[HW]**.

| Signal | GPIO | Notes |
|--------|------|-------|
| CS | 37 | |
| DC | 34 | Plain GPIO, not an SPI signal: low = command, high = data |
| RST | 33 | |
| BL | 38 | Backlight |
| SCLK | 36 | |
| SDA | 35 | **Bidirectional** data: 3-wire SPI (`spi_3wire = true`, `readable = true`), no MISO |

### MicroSD — SPI

**[SRC]**, from the official example `M5Cardputer/examples/Basic/sdcard/sdcard.ino`.
With Arduino's `SPI` object it runs on **GP-SPI2** (FSPI).

| Signal | GPIO |
|--------|------|
| CS | 12 |
| SCLK | 40 |
| MISO | 39 |
| MOSI | 14 |

### Audio — I2S

**[SRC]**, from `M5Unified.cpp` (microphone and speaker config for `board_M5Cardputer`).

| Device | Signal | GPIO | Notes |
|--------|--------|------|-------|
| Mic SPM1423 (PDM) | Data | 46 | `pin_data_in` |
| Mic SPM1423 (PDM) | Clock | 43 | Passed as `pin_ws`: in PDM mode the clock goes out on the WS pin |
| Speaker amp NS4168 | BCLK | 41 | Speaker runs on `I2S_NUM_1` |
| Speaker amp NS4168 | WS / LRCK | 43 | |
| Speaker amp NS4168 | Data out | 42 | |

**GPIO43 is a shared pad**: microphone clock and speaker word-select. Mic and
speaker cannot run at the same time on this wiring.

### Keyboard, IR and misc

| Function | GPIO | Source |
|----------|------|--------|
| Keyboard select (3-bit address to a 3→8 decoder) | 8, 9, 11 | **[SRC]** `IOMatrix.h` |
| Keyboard read (input, internal pull-up) | 13, 15, 3, 4, 5, 6, 7 | **[SRC]** `IOMatrix.h` |
| IR transmitter | 44 | **[SRC]** example `ir_nec.ino` |
| IR receiver | none found | See [[Open Questions]] |
| Button (BtnA, also BOOT) | 0 | **[SRC]** `M5Unified.cpp` |
| LED | 21 | **[SRC]** M5Unified's LED pin table |
| Grove port (external I2C) | SCL 1, SDA 2 (+ 5 V, GND) | **[SRC]** `M5Unified.cpp` |

The Grove port is the **only** user-accessible GPIO: two pins.

Details of the keyboard: [[Keyboard Matrix]]. SPI layout: [[SPI: Pads, Buses and Controllers|SPI-Pads-Buses-Controllers]].
