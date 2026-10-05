# PlatformIO Setup

## Working `platformio.ini`

Compiles, links, flashes and boots cleanly on a Cardputer V1 **[HW]**.

```ini
[env:cardputer]
platform = espressif32
board = m5stack-stamps3
framework = arduino

build_flags =
    -DARDUINO_USB_MODE=1        ; native USB, no external UART
    -DARDUINO_USB_CDC_ON_BOOT=1 ; Serial goes out through USB-CDC
; No -DBOARD_HAS_PSRAM: the chip has no PSRAM

board_build.partitions = default_8MB.csv  ; must fit the REAL 8 MB flash
monitor_speed = 115200

lib_deps =
    m5stack/M5Cardputer@^1.0.1
```

`^1.0.1` resolves to M5Cardputer **1.1.1** (and pulls M5Unified, M5GFX and
IRremote). Check what you actually build with `pio pkg list`.

## The 16 MB partition table boot loop **[HW]**

**Symptom:** after flashing, black screen and nothing on the serial monitor. Even
known-good firmware may look dead.

**What really happens:** reading the serial port without toggling DTR/RTS shows
the ROM banner about **40 times per second**, always
`rst:0x3 (RTC_SW_SYS_RST)`: the device resets before the application starts.

**Cause:** the second-stage bootloader checks every partition against the flash
size in its own header (8 MB). `esp_partition_table_verify` returns
`ESP_ERR_INVALID_SIZE` if `offset + size` exceeds it. With `default_16MB.csv`,
`app1` ends at `0xC90000` > `0x800000`, so the table is rejected and the
bootloader calls `bootloader_reset()`. No message is printed because the Arduino
bootloader is built with `CONFIG_BOOTLOADER_LOG_LEVEL_NONE`.

**Why nobody catches it:** the build does not check that partitions fit the
physical chip, so it compiles fine.

**Fix:** `board_build.partitions = default_8MB.csv`. After flashing: one boot, no
loop.

## PSRAM flag **[HW]**

`-DBOARD_HAS_PSRAM` does not create PSRAM; it only makes the Arduino core try to
initialise it. On this chip that only produces `PSRAM ID read error`. Remove it.
Design for ~512 KB of internal SRAM.

## USB-CDC

There is no USB-UART bridge: the serial port **is** the ESP32-S3's own USB in CDC
mode. Without the two USB flags, `Serial.print()` does not reach the USB-C port.
On reset the SoC destroys and re-creates the USB device, so the port disappears
briefly and early ROM output is lost.

On Linux, add your user to the `dialout` group (re-login needed) to open the port.

If upload fails, enter the bootloader manually: hold **BOOT** (G0), press and
release **RESET**, release BOOT.

## Command reference

| Action | Command |
|--------|---------|
| Build | `pio run` |
| Flash | `pio run -t upload` |
| Serial monitor | `pio device monitor` |
| Download libraries only | `pio pkg install` |
| Resolved versions | `pio pkg list` |

If `pio` was installed by the VS Code extension it is not on `PATH`:
`~/.platformio/penv/bin/pio`.
