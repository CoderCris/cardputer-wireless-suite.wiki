# SPI: Pads, Buses and Controllers

"Two devices share SPI" can mean three different things, with different
consequences. Pin numbers are in [[Hardware Overview]]. Everything on this page is
**[SRC]**: read from code and datasheets, not observed.

## Three layers

```
  INSIDE THE ESP32-S3 (changed by writing registers)          PCB (copper, fixed)
 ┌─────────────────────────────────────────────────────────┐
 │ SPI0/SPI1 ── MSPI ── internal flash        (not yours)   │
 │                                                          │
 │  CONTROLLER           ROUTING                 PAD        │
 │  ┌─────────┐     ┌──────────────────┐                    │
 │  │ GP-SPI2 │════►│                  │──► 40 ─────────────┼── SCLK ─┐
 │  │ (FSPI)  │════►│   GPIO Matrix    │──► 14 ─────────────┼── MOSI ─┤ MicroSD
 │  │         │◄════│   (+ IO MUX)     │◄── 39 ─────────────┼── MISO ─┤
 │  │         │════►│                  │──► 12 ─────────────┼── CS  ──┘
 │  └─────────┘     │                  │                    │
 │  ┌─────────┐     │                  │                    │
 │  │ GP-SPI3 │════►│                  │──► 36 ─────────────┼── SCLK ─┐
 │  │         │◄═══►│                  │◄─► 35 ─────────────┼── SDA  ─┤ ST7789
 │  │         │════►│                  │──► 37 ─────────────┼── CS  ──┤
 │  └─────────┘     │                  │──► 34 ─────────────┼── DC  ──┘
 │  plain GPIO ════►│                  │   (DC is not SPI)  │
 │                  └──────────────────┘                    │
 └──────────────────────────────────────────────────────────┘
```

**Controller.** The silicon block that does the SPI work: generates the clock,
shifts bits, drives its CS lines, signals completion by interrupt or DMA. The S3
has four; SPI0/SPI1 form the MSPI that runs code from flash and are not
available. That leaves **two general-purpose controllers: GP-SPI2 and GP-SPI3**.
ESP32-S3 TRM, chapter *SPI Controller (SPI)*.

**Routing.** A controller's internal signals do not go to fixed pins. The
**IO MUX** connects some signals directly to specific pads; the **GPIO Matrix**
can send almost any signal to almost any pad, with a small delay. This is a
**software** decision (registers). ESP32-S3 TRM, chapter *IO MUX and GPIO Matrix
(GPIO, IO MUX)*.

**Pad and copper.** The physical chip pin and what M5Stack soldered it to. No
register changes that.

## Three ways to "share"

| What is shared | Decided in | Consequence | On the Cardputer V1 |
|---|---|---|---|
| Pad (same copper, two chips) | PCB | Mutual exclusion | GPIO43: mic clock ↔ speaker WS |
| Bus (common SCLK/MOSI/MISO, one CS per chip) | PCB | Normal SPI use; CS selects | None |
| Controller | Your code | Re-route between transactions, never overlap | Avoidable today |

## Allocation

| Device | Controller | Chosen by | Source |
|---|---|---|---|
| ST7789 display | GP-SPI3 (`SPI3_HOST`) | M5GFX autodetection | `M5GFX/src/M5GFX.cpp` |
| MicroSD | GP-SPI2 (FSPI) | Arduino's `SPI` object | `cores/esp32/esp32-hal-spi.h` (`FSPI 0`), `esp32-hal-spi.c` (`_spi_bus_array[0]` = `DR_REG_SPI2_BASE`) |

With display and SD both in use, **no general-purpose SPI controller is left**.
That is the real constraint, not a shared pin. The often-quoted "GPIO12: display
CS ↔ SD MOSI" conflict comes from a wrong pin table: the display CS is 37, and the
SD uses 12 as CS and 14 as MOSI.

Neither bus uses the S3's native FSPI IO MUX pads (10–13); both go through the
GPIO Matrix. The matrix delay mostly hurts **inputs** (MISO arrives late relative
to the sampling edge), which caps read speed — a plausible reason why M5GFX writes
the display at 40 MHz but reads at 16 MHz. The SD example starts at 25 MHz.

## Adding a third SPI device

Count pads first: the Grove port exposes **two** GPIO, and SPI needs at least
three plus CS. If pads were available:

1. **Time-multiplex a controller.** Finish the last transaction, release the
   driver, re-route to the other device's pads, switch back afterwards. The CS of
   the device left without a controller **must be held high** as a plain GPIO, or
   it may consider itself selected. For the SD card, close files first: FAT
   buffers still in RAM are lost.
2. **Share a bus.** Same SCLK/MOSI/MISO, own CS; ESP-IDF's `spi_master`
   supports several devices per controller (`spi_bus_add_device`). Requires access
   to the lines, which the Cardputer does not give without soldering.
3. **Bit-bang.** Generate SPI by toggling GPIO. Works on any pad, costs CPU time,
   timing depends on software.
