# Roadmap

Last updated 2026-11-16.

The goal is a **modular security multitool firmware** for the M5Stack Cardputer
V1, in the spirit of a Flipper Zero, built for **defensive and educational use**:
see how Wi-Fi, BLE and IR capture work from the inside, so they can be detected
and defended against. Every tool is written in small, heavily commented pieces,
and the hardware behaviour behind each one is documented in this wiki.

Milestones are ordered by **technical dependency** only. A dependency is real if
the next piece needs one of four things: code that does not exist yet, a physical
resource another piece holds, a measurement not yet taken on hardware, or hardware
that is not on the bench.

Milestone numbers are kept stable because branches (`hito-NN-…`) refer to them,
so there are gaps (2b and 6 were retired).

## Status vocabulary

"Compiled" means it builds and links. "Verified on hardware" means it was flashed
and observed on a real Cardputer V1. Nothing here is called working until it has
been observed.

## Tools

| # | Tool | Peripheral / protocol | Depends on | Status |
|---|------|-----------------------|------------|--------|
| 1 | Interactive terminal | ST7789 display on GP-SPI3, GPIO keyboard matrix | Nothing | Verified on hardware |
| 2 | MicroSD logger | SD card in SPI mode on GP-SPI2, FatFs | 1 | Mount code written, not yet flashed with a card; no file write yet |
| 3 | Wi-Fi sniffer | `esp_wifi` promiscuous mode, 2.4 GHz radio | 1; milestone 2 only for persistence | Piece 1 compiled, not flashed |
| 4a | IR transmitter | RMT on the IR LED (GPIO44) | 1; launcher | Not started |
| 4b | IR capture and replay | RMT in receive mode | 4a; **external IR receiver on the Grove port** | Blocked on hardware |
| 5 | BLE scanner | BLE advertising, same radio as Wi-Fi | Launcher that can release the radio; heap measurement | Not started |
| 7 | Audio side channel | PDM microphone over I2S (GPIO43 / GPIO46) | 1; launcher | Not started, experimental |
| 8 | Navigator | A view over the shared record store | Store holding data from at least two tools | Not started |

### Wi-Fi sniffer pieces

| Piece | What it adds | Status |
|-------|--------------|--------|
| 1 | Frame counters by type (management / data / misc) on a fixed channel | Compiled |
| 2 | Capture pipeline: the callback copies into a queue, a consumer task feeds display and SD | Not started |
| 3 | 802.11 header decoding and a bounded table of access points | Not started |
| 4 | Channel hopping | Not started |
| 5 | Session persistence to MicroSD | Not started; file format undecided |

## Platform layers

Shared code that tools need. Each is built inside the milestone that first needs
it, never ahead of time.

| Layer | What it is | Depends on | Built in |
|-------|------------|------------|----------|
| Capture pipeline | Queue between the producer (driver callback or interrupt) and a consumer task | Nothing | Milestone 3, piece 2 |
| Output contract | Tools emit records; the display is just one consumer | Pipeline | Milestone 3, piece 2 |
| Session persistence | One append-only file per boot on the SD card | Milestone 2 verified on hardware; pipeline; file format decided | Milestone 3, piece 5 |
| Launcher and tool lifecycle | Every tool has start, tick and stop, and declares the resources it holds | Two tools to choose between | Before the second tool (4a or 5) |
| In-RAM projections | Bounded tables of entities (AP, station, BLE device) derived from observations | Pipeline; heap measured with the radio on | Milestone 3, piece 3 |
| Inter-MCU link | Custom protocol over I2C or UART on the Grove port | A second microcontroller; a free Grove port; a tool that needs it | No date |

## Dependency graph

```
1 (display + keyboard) ── verified
   │
   ├─> 2 (SD: mount and write) ──────────────────────┐
   │                                                 │
   ├─> 3 (Wi-Fi sniffer)                             │
   │      piece 1  counters                          │
   │      piece 2  pipeline + output contract        │
   │      piece 3  802.11 header + AP table          │
   │      piece 4  channel hopping                   │
   │      piece 5  session persistence <─────────────┘
   │        │
   │        └─> Launcher and lifecycle (stop the sniffer, release the radio)
   │               │
   │               ├─> 4a (IR transmit) ──> 4b (capture; external receiver)
   │               ├─> 5 (BLE; shares the radio with 3)
   │               └─> 7 (audio; experimental)
   │
   └─────────────> 8 (navigator) <── store with data from two tools
```

## Why each dependency exists

**SD → persistence.** The mount code has never run with a card inserted and no
write exists. Two hardware measurements are needed first: that mounting works,
and the worst-case latency of a write (FatFs blocks while it updates the
allocation table). That latency sizes the capture queue. Sniffer pieces 1–4 do
not need the SD card.

**Pipeline → anything that captures.** The promiscuous callback runs inside the
Wi-Fi driver task on core 0; while it runs, the next frame is not delivered.
Drawing is a long SPI transaction and an SD write can block for hundreds of
milliseconds, so neither can happen there. The same pattern later serves BLE
(host callback) and IR (RMT interrupt).

**Heap measurement → projections and BLE.** There is no PSRAM (see
[[Hardware Overview]]), so the heap left after the Wi-Fi driver starts is the
whole budget for the queue and the tables. That number comes from flashing
piece 1.

**Launcher → 4a, 5 and 7.** Today the firmware starts the sniffer
unconditionally and cannot stop it. For BLE the constraint is physical: Wi-Fi and
BLE share the single 2.4 GHz radio, so two passive captures at once time-share
the antenna and both lose frames. The launcher also owns the resource table:
radio, GP-SPI2, Grove port, and the GPIO43 pad shared by microphone and speaker.

**IR receiver → 4b.** The Cardputer V1 has an IR transmitter only. Sending known
codes needs nothing else; capturing needs a receiver on the Grove port.

**Grove port → 4b and a coprocessor exclude each other.** The Grove port is the
only expansion point: two GPIO.

## Retired

- **2b, logger without M5Unified** and **6, Wi-Fi rewrite in pure ESP-IDF.**
  Both re-implemented an existing tool at a lower level without adding a
  capability. The sniffer already calls the ESP-IDF `esp_wifi` API directly;
  Arduino only brings the driver up. A lower-level rewrite stays an option if a
  concrete framework limit appears.

## Legal and scope note

Capture tools here are passive. Anything that transmits (IR replay, any future
injection) is kept behind an explicit step in the interface. Only use this
firmware on equipment and networks you own or are authorised to test.

## How to help

- **Flash and report.** The most useful contribution is an observation on real
  hardware: what you flashed, what the screen and serial monitor showed, on which
  unit. Open an issue.
- **Answer an [[Open Questions|open question]]**, especially anything that needs
  the official schematic.
- **Correct a fact.** Every claim in this wiki carries a provenance tag; if your
  hardware disagrees with a **[SRC]** or **[SPEC]** fact, hardware wins.
