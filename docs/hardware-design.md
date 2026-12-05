# Picostation main board: design

Status: proposal, for review.
Nothing here is ordered or laid out yet.
Part numbers are recommendations; check stock and price (JLCPCB/LCSC, Digi-Key) when you pick them in atopile.

This is written for a software engineer.
Where a choice is a hardware convention rather than a judgement, it says so, so you know which ones are worth arguing with.

## The board at a glance

```text
                      back USB-C "power"                         back USB-C "data"
                      (5 V in + debug data)                       front USB-C pad ×2
                             │                                            ▲
               ┌─────────────┴──────────────┐                             │ 5 V, switched
               │ eFuse → 5 V                │                       ┌─────┴──────┐
               │ buck 3.3 V, buck 1.1 V     │                       │ USB2514B   │
               │ LDO 2.5 V, LDO 3.3 V audio │                       │ 4-port hub │
               └─────────────┬──────────────┘                       └─────▲──────┘
                             │ D+/D-                                      │ USB full speed
                      ┌──────┴──────┐  JTAG                        ┌──────┴──────┐
                      │  FT4232H    ├─────────────┐   SWD, UART    │   RP2350B   ├── QSPI: 16 MB flash, 8 MB PSRAM
                      │  4 ports    ├─────────────┼───────────────►│             ├── SD slot (6 lines)
                      └─────────────┘  UART+DTR   │                │             ├── I2S → PCM5102A → 3.5 mm jack
                                                  ▼                │             ├── power button, RGB LED
            ┌─────────┐  32-bit SDRAM bus   ┌───────────┐ config + │             ├── HDMI DDC + hot-plug
            │ SDRAM×2 │◄───────────────────►│ ECP5 45K  │◄─────────┤             │
            └─────────┘                     │ pico_gs2  │ GPU link └─────────────┘
                                            └─────┬─────┘
                                                  │ TMDS
                                             back HDMI
```

The atopile project in `hw/` is this diagram as code: `hw/main.ato` wires the blocks, and each block is a module in `hw/modules/`.

## What is decided, and what you should decide

| Question | Recommendation | Confidence |
|---|---|---|
| ECP5 size and package | LFE5U-45F in CABGA381, 85F-compatible | high |
| Who configures the ECP5 | the RP2350, over slave SPI; no FPGA flash | high |
| Two SDRAMs | one 32-bit bus, shared command lines, separate clocks and chip selects | high |
| FTDI | FT4232H on the back power port | high |
| Extra power for rumble | not needed: USB-C's built-in 3 A at 5 V, no PD chip | medium (check your pads) |
| USB hub | USB2514B, ports switched by the hub | medium (low-speed pads, below) |
| SD interface | wire all six lines; SPI mode first, 4-bit SD by PIO later | high |
| RP2350 package | RP2350B (48 GPIO) | high |
| PCB | 6 layers (4 is possible but tight under a 0.8 mm BGA) | medium |

## The ECP5

**Part:** LFE5U-45F-8BG381C, with the LFE5U-85F-8BG381C as the drop-in upgrade.

- **Why 45K:** pico_gs2 fits the ICEpi Zero's 25K today.
  The 45K roughly doubles the logic and block RAM for later features (more texture cache, HDMI audio, a faster link).
- **Why CABGA381:** it is the smallest package that the 25F, 45F and 85F all come in, with the same ball map.
  Lattice designs the family so that a board for the 85F takes the smaller ones, as long as you only use balls that are I/O on every density.
  Some balls are I/O on the 85F and unconnected on the smaller chips, so when you assign pins, use the 45F's pin list and you are safe on both.
  Do check Lattice's pinout files for the two parts side by side before layout; it is a one-hour job and the only real risk in this choice.
- **LFE5U, not LFE5UM:** the "M" parts add SERDES transceivers, which DVI doesn't need (pico_gs2 drives TMDS from ordinary I/O, as the ICEpi Zero does).
- **Speed grade -8:** pico_gs2 just meets 75 MHz on the ICEpi Zero's chip, and nextpnr's default is the slowest grade.
  The fastest grade gives headroom for little extra money.
  -6 works if -8 is hard to get.
- **Clock:** a 50 MHz oscillator, the ICEpi Zero's, so `board/top.sv`'s PLL settings carry over unchanged.
- **I/O voltage:** every bank at 3.3 V.
  The SDRAM is 3.3 V, TMDS uses LVCMOS33D pseudo-differential outputs as on the ICEpi Zero, and the RP2350 is 3.3 V.
- **Power:** VCC 1.1 V (core), VCCAUX 2.5 V, VCCIO 3.3 V.
  Follow Lattice's ECP5 hardware checklist (FPGA-TN-02038) for decoupling, and the ICEpi Zero schematic (pico_gs2's `external/icepi-zero`) as a working reference.

**Pins pico_gs2 needs (about 85 of the package's ~200 I/O):**

| Group | Pins |
|---|---|
| SDRAM shared command (A0-12, BA0-1, RAS#, CAS#, WE#, CKE) | 19 |
| SDRAM per chip (CLK, CS#, DQM0-1, DQ0-15) × 2 | 40 |
| TMDS (4 pairs) | 8 |
| GPU link to the RP2350 (SCK, MOSI, MISO, CS#, ATTN, 8 spare) | 13 |
| Serial link from the FTDI (RX, TX, DTR#) | 3 |
| Clock, debug LEDs | 3 |

The spare bandwidth is a gift: route a few extra lines to test points or a header.

## Who configures the ECP5: the RP2350 (recommended)

An FPGA forgets its design at power-off.
On power-up, something has to send it the bitstream (about 1.2 MB for the 45K uncompressed, about 2.4 MB for the 85K; `ecppack --compress` shrinks it a lot, and pico_gs2 already compresses).

**Option A: its own SPI flash** (the ICEpi Zero's way).
The ECP5 reads the flash by itself at power-up.
Simple and independent of the RP2350, but the bitstream is updated through the FPGA's JTAG or by the FPGA passing data through to its flash.

**Option B: the RP2350 sends it** (recommended).
Strap the ECP5's CFG[2:0] pins to 001 (slave SPI).
The RP2350 pulls PROGRAMN low, waits for INITN, clocks the bitstream into CCLK/SI with CSSPIN low, and waits for DONE.
At 30-50 MHz this takes a fraction of a second.

Why B:

- **The bitstream becomes a file.** The BIOS keeps a default in the RP2350's flash, and a game on the SD card can carry its own.
  A game that wants a different GPU (HDMI audio, a bigger texture cache) just ships it.
  This is the strongest reason, and it fits your boot-flow idea (the BIOS loads the game from SD into RP2350 RAM, GPU SDRAM and PSRAM).
- **One firmware update updates both chips.**
- **One fewer chip.**
- **It can't brick:** the RP2350 has a boot ROM that can always be reached over SWD, and the ECP5's JTAG is always live.

The costs:

- **The GPU depends on the RP2350's firmware** to come up at all.
  The BIOS needs a small, well-tested loader, and a fallback (the default bitstream) when a game's is bad.
- **Seven RP2350 pins** (CCLK, SI, SO, CSSPIN, PROGRAMN, INITN, DONE).
  The RP2350B has the pins.
- **Flash space:** 1-2.5 MB of the 16 MB flash.

Development keeps working as on the ICEpi Zero: the FTDI's JTAG port loads a bitstream into the ECP5 directly (`openFPGALoader -c ft4232`), whatever the RP2350 is doing.

If you want a safety net, add an **unpopulated** footprint for a SPI flash on the ECP5's master-SPI pins and two strap resistor positions for CFG.
Moving two resistors and fitting the flash turns the board back into option A.
It costs a few square millimetres; I'd include it on the first spin only.

## SDRAM: two chips, one 32-bit bus

**Part:** Winbond W9825G6KH-6 (32 MB, 16-bit, 3.3 V), the chip pico_gs2 already drives, × 2 = 64 MB.

The two chips share one set of address and command lines (19 pins), and each has its own clock, chip select, byte masks and 16 data lines.
That gives the gateware two choices from the same board:

- **32 bits wide:** both chip selects together, twice the bandwidth.
  Bandwidth is what limits pico_gs2's drawing (host-interface.md §15: SDRAM sets the cost of a drawn block), so this is where the second chip pays off.
- **Two ranks of 16 bits:** select one chip at a time, twice the capacity at today's bandwidth.

**pico_gs2 today uses one chip.** It runs unchanged on chip 0 of this board (32 MB, the same memory map); using the second chip is a gateware change for later.

Layout notes: keep the shared lines short and the two chips close together, either side of the ECP5's SDRAM banks; length-match each chip's data lines to its clock loosely (at 75-100 MHz, within a centimetre is fine).

## The RP2350

**Part:** RP2350B (QFN-80, 48 GPIO), not the RP2350A (30 GPIO): see the pin budget below.
Not the RP2354 with built-in flash: its 2 MB can't also hold a bitstream and a BIOS.

- **Boot flash:** Winbond W25Q128JVSIQ (16 MB), on QSPI chip select 0.
  Holds the firmware, the BIOS and the default GPU bitstream.
- **PSRAM:** AP Memory APS6404L-3SQR (8 MB, QSPI, 3.3 V) on the same QSPI clock and data lines, chip select 1 on GPIO47.
  This is the arrangement the Pimoroni Pico Plus 2 uses, so the SDK supports it.
- **Crystal:** 12 MHz.
- **Core supply:** the RP2350's own switching regulator (one 3.3 µH inductor), per Raspberry Pi's hardware design guide.

**Pin budget (RP2350B, 48 GPIO):**

| Use | Pins |
|---|---|
| ECP5 configuration | 7 |
| GPU link (SPI, ATTN) | 5 |
| GPU link spare lines (a faster parallel link later) | 8 |
| SD card (CLK, CMD, DAT0-3, detect) | 7 |
| I2S audio (BCLK, LRCLK, DIN) and mute | 4 |
| Console UART to the FTDI | 2 |
| HDMI DDC (I2C) and hot-plug | 3 |
| USB-C CC sensing (ADC) | 2 |
| Hub reset, FPGA power enable | 2 |
| Power button, RGB LED | 2 |
| PSRAM chip select (GPIO47) | 1 |
| **Total** | **43** |

That leaves five spare, which is about right.
Pin rules for when you assign them in atopile:

- The GPU link on a hardware SPI's pins, so the SDK's SPI driver works on day one (PIO later).
- SD DAT0-DAT3 on four consecutive GPIOs, so a PIO program can drive them.
- The CC sense lines on ADC pins (GPIO40-47 on the B).
- I2S BCLK and LRCLK adjacent, for PIO side-set (pico_racer2 plan 11).

## The GPU link

pico_gs2's SPI link (host-interface.md §11) is SCK, MOSI, MISO, CS# and ATTN, up to about 15 MHz: about six times the USB serial link, about 1,500 triangles a frame at 60 fps.

The board also wires **eight spare lines** between the two chips.
They cost nothing now, and they leave room for a wider link later (for example an 8-bit PIO bus, several times faster than SPI) without a new board.

## Debug: FT4232H

**Part:** FTDI FT4232HL, with a 12 MHz crystal and a 93LC56B EEPROM.

It has four ports on one USB connection.
Only ports A and B can do JTAG/SWD (FTDI calls this MPSSE); C and D are UARTs.
That maps onto the board exactly:

| Port | To | Used by |
|---|---|---|
| A (MPSSE) | ECP5 JTAG | openFPGALoader, loading bitstreams during development |
| B (MPSSE) | RP2350 SWD and RUN | OpenOCD (RP2350 support), flashing and debugging firmware |
| C (UART) | ECP5 serial link, with DTR# | gs-host and pico_racer2 on Linux, exactly as on the ICEpi Zero |
| D (UART) | RP2350 UART | the RP2350's console |

Port C is the one I'd most want: the whole Linux-first development path (gs-host, `racer` driving the GPU over `/dev/ttyUSB*`) keeps working on the console, so the game can run on a PC against the real board before the RP2350 port exists.
The FT4232H's UARTs go faster than the ICEpi Zero's FT231X, so the serial link can speed up too.

The FT2232H (two MPSSE ports) would cover JTAG and SWD but loses both UARTs; the FT4232H costs a little more and is worth it.

**Where it plugs in:** on the back USB-C power port's data pins.
USB-C carries USB 2.0 data next to the power, so one cable from a PC powers the console and gives you all four ports, and a phone charger just powers it.
The EEPROM names the four ports, so they appear predictably on Linux.

## Power

### Do you need USB Power Delivery for rumble? No

USB-C has two ways to ask for power:

1. **Current advertisement (built in, no chip):** the charger puts a resistor on the CC pin that says "5 V at 0.5, 1.5 or 3 A".
   The console reads that voltage with the RP2350's ADC.
   Nearly every USB-C charger offers 5 V at 3 A this way: **15 W**.
2. **USB Power Delivery (PD):** a protocol over the CC pin to ask for 9, 15 or 20 V.
   It needs a controller chip (and then a regulator to get 5 V back for the ports).

A pad with rumble is still a USB device, and USB devices are built to run from an ordinary 500 mA port; the rumble motors fit inside that.
So the console needs 500 mA per port, not more:

| Load | Current at 5 V (estimate) |
|---|---|
| Three USB ports at 500 mA | 1.5 A |
| ECP5, two SDRAMs, RP2350, FTDI, hub, SD, DAC (about 2.5 W, through the regulators) | 0.6 A |
| HDMI 5 V pin, LED | 0.1 A |
| **Total** | **about 2.2 A** |

That fits in 3 A with room to spare, so **no PD chip**.
The firmware reads the CC voltage at power-up: at 3 A everything is on; at 1.5 A (a PC port, the debug cable) it can limit the ports or turn rumble down; at 0.5 A it says so on screen.

If a later pad or accessory needs more (a charging dock for wireless pads, say), the upgrade is an ST STUSB4500 (atopile has a package) asking for 9 V, plus a 5 V buck.
I'd leave it off this board.
Measure your actual pads with a USB power meter first; that turns the "medium" in the summary table into a "high".

### Regulators

| Rail | For | Part | Notes |
|---|---|---|---|
| 5 V | USB ports, HDMI 5 V, LED | eFuse (TI TPS25947 or similar) after the connector | current limit, inrush, reverse protection, plus a TVS diode |
| 3.3 V | everything digital | buck, TI TPS563201 (3 A) | always on while plugged in |
| 1.1 V | ECP5 core | the same TPS563201, set to 1.1 V | enabled by the RP2350 |
| 2.5 V | ECP5 VCCAUX | LDO from 3.3 V (TI TLV75901) | tens of mA |
| 3.3 V audio | PCM5102A analog side | LDO from 5 V (TI TLV75901) | keeps digital noise out of the jack |
| 1.1 V | RP2350 core | the RP2350's own regulator | one inductor |

Why bucks for the big rails: dropping 5 V to 1.1 V with a linear regulator wastes about 80% as heat, inside a small case.
Using the same buck twice means one part to learn and one footprint.
atopile has packages for the TPS563201 and TLV75901.

**Power-on and the power button:** the 3.3 V rail is always on while power is plugged in.
The RP2350 sleeps there (a few mA) and wakes on the button.
It then turns on the ECP5's 1.1 V rail, loads the bitstream, releases the hub's reset, and lights the LED.
Off is the reverse.
This needs no power-latch circuit, and the button is just a GPIO.
Lattice doesn't require a power-up order for the ECP5's rails; the RP2350 keeps PROGRAMN low until they are all up.

## USB hub and ports

**Part:** Microchip USB2514B (four ports, 24 MHz crystal).

The RP2350's USB is full speed (12 Mbit/s) only.
A USB 2.0 hub works behind a full-speed host; it just runs at full speed.
Pads, keyboards and a thumb drive all work at full speed (the thumb drive slowly: about 1 MB/s).

- **Port power:** the USB2514B switches each port's 5 V itself and reads each port's over-current flag, so the RP2350 spends no pins on it.
  Each port gets a current-limited switch (TI TPS2553 or Diodes AP22652, set to about 0.9 A) so a shorted cable can't brown out the console.
- **Ports:** front left and right (pads), back data, and one spare (an internal header).
- **Connectors:** USB-C 16-pin receptacles (USB 2.0 only; no SuperSpeed lines to route), with 56 kΩ pull-ups on CC (the "I'm a 500 mA host" resistor), and a USBLC6-2 ESD diode per port.
- Cheaper alternatives if cost matters: WCH CH334 or Terminus FE1.1s.
  The USB2514B has the better documentation, which matters more on a first board.

**The one real risk on this board: low-speed pads behind a hub.**
Some cheap pads are low speed (1.5 Mbit/s).
A full-speed host reaching a low-speed device through a hub needs special "preamble" packets, and TinyUSB's RP2040/RP2350 host support for that is reported flaky ([TinyUSB issue 2517](https://github.com/hathach/tinyusb/issues/2517)).
Full-speed pads (most modern ones, including Xbox and PlayStation pads) are fine.
**Before ordering boards,** try your pads on a Raspberry Pi Pico 2 with a cheap USB hub and TinyUSB's host example.
If low speed fails and you need it, the fallback is Pico-PIO-USB for the front ports, which costs CPU time.

## SD card

**Interface: wire all six lines, start with SPI mode, move to 4-bit SD mode later.**

- **SPI mode** uses four of the lines, is simple, and works with every card and the common FatFs drivers.
  About 2-3 MB/s in practice.
- **4-bit SD mode** (via PIO; carlk3's no-OS-FatFS library supports both on the RP2040/RP2350) is several times faster, roughly 10-20 MB/s.

Loading 32 MB of game data takes about 15 seconds over SPI and a few seconds in 4-bit mode, so the faster mode is worth having, but not on day one.
Wiring all six lines now (DAT0-3 on consecutive GPIOs) means the board supports both and the choice is just firmware.

**Socket:** full-size push-push with a card-detect switch (e.g. Hirose DM1AA-SF-PEJ(82)), with pull-ups on CMD and DAT0-3.
An optional P-MOSFET on the card's 3.3 V lets the RP2350 power-cycle a card that hangs, which happens more than you'd hope.

## Audio

As decided (pico_gs2 ADR 0011, pico_racer2 plan 11): the RP2350 drives an I2S DAC with PIO and DMA, and the ECP5 stays graphics only.

**Part:** TI PCM5102A, line out (2.1 Vrms) to the back 3.5 mm jack.
It makes its own negative supply, needs no master clock (SCK to ground), FMT low for I2S, and its XSMT pin (mute) on a GPIO so power-up is silent.
Its analog side gets its own 3.3 V LDO.

Line out suits powered speakers and amplifiers.
For headphones, add a small headphone amplifier later; the MAX98357A is a speaker amplifier, the right choice for a portable, not this jack.

## HDMI

The ECP5 drives DVI (TMDS) from four LVCMOS33D pairs, as on the ICEpi Zero.

**Part:** TI TPD12S016, an HDMI companion chip: ESD protection on all the TMDS lines, the current-limited switch for the connector's 5 V pin (a sink needs it to read EDID), and level shifting for DDC (I2C) and hot-plug detect.
Route DDC and hot-plug to the RP2350, so the BIOS can read the TV's EDID and notice a cable.

Layout: route each TMDS pair as a 100 Ω differential pair, matched within a pair, short, on one layer, with ground under it.

## Front panel

- **Power button:** a tactile switch on a GPIO (wake from sleep).
  Hold-to-reset can be firmware, or a hardware reset if the button also reaches RUN through an RC delay.
- **RGB LED:** a WS2812B-2020 (one data pin, any colour, atopile has a package) at 5 V, its data through a 74AHCT1G125 buffer, because 3.3 V is below its logic threshold at 5 V.
  A light pipe carries it to the front.

## The PCB

- **Layers: 6** (signal, ground, signal, power, ground, signal) recommended.
  The CABGA381 is a 17 mm package with 0.8 mm ball pitch on a 20 × 20 grid, and the inner rows need several routing layers to escape; JLCPCB does 6-layer boards with 0.8 mm BGAs cheaply.
  4 layers is possible with via-in-pad, at the cost of a harder layout.
- **Assembly:** have the BGA, the QFNs and the fine-pitch parts assembled by the fab (JLCPCB/PCBWay); hand-soldering a BGA isn't practical.
- **Impedance:** 90 Ω differential for USB, 100 Ω for TMDS; the fab's impedance calculator gives the trace widths for its stack-up.
- **Size:** none of this needs a big board; the case and connectors will set it.

## atopile

The project is in `hw/`, pinned to **atopile 0.15.9**, the last release of the open-source command-line tool on PyPI.
atopile 0.16 and later moved to a browser workspace (app.atopile.io); the `.ato` language is the same family, so moving later is possible.

```sh
uv tool install atopile==0.15.9     # or pipx install atopile==0.15.9
cd hw
ato build                           # checks the design, writes build/ and updates layouts/default/default.kicad_pcb
```

What is there now is the skeleton: every block on the diagram as a module with its interfaces (power rails, SPI, USB, I2S, SDRAM buses, TMDS pairs), the wiring between them in `main.ato`, and the voltage of every rail as an assertion the build checks.
`ato build` passes; it warns that no block has a part yet, which is expected.

The next steps, in order:

1. **Add parts.** `ato create part --search <MPN>` (it needs `ato auth login` first) fetches a part's symbol and footprint from LCSC into `hw/parts/`.
   For common parts, use atopile's packages instead (`ato add atopile/ti-tps563201`, `atopile/ti-tlv75901`, `atopile/usb-connectors`, `atopile/worldsemi-ws2812b`, `atopile/st-stusb4500` if PD is ever wanted).
   There is an `atopile/raspberry-rp2040` package but no RP2350 one yet; its source is the best template for writing ours.
2. **Fill in each module**: put the part inside, connect its pins to the module's interfaces, and add its passives (decoupling, pull-ups, crystals).
3. **Assign pins** on the ECP5 and the RP2350, following the rules above.
4. **Lay out in KiCad**: open `hw/layouts/default/default.kicad_pcb`; atopile keeps it in step with the code.

## Open questions for you

- **The machine's name** is still open, and so is the repo's.
- **Low-speed pads:** test yours on a Pico 2 and a hub (above) before the hub choice is final.
- **The unpopulated ECP5 flash footprint:** include it on the first spin (my recommendation), or trust option B?
- **Headphones** on the 3.5 mm jack, or line out only?
- **Debug on the power port:** fine for you, or do you want a separate, internal debug connector so the back port is power only?

## References

- pico_gs2: `docs/design/host-interface.md` (§9 memory, §10 serial link, §11 SPI link), `board/top.sv` (SDRAM and TMDS pins), `board/icepi_zero.lpf`.
- pico_racer2: `docs/plans/11-sound.md` (PR 1).
- Lattice: ECP5 family data sheet (FPGA-DS-02012), sysCONFIG guide (FPGA-TN-02039), hardware checklist (FPGA-TN-02038), the ECP5 evaluation board user guide (FPGA-EB-02017, its table 3.3 gives CFG = 001 for slave SPI).
- Raspberry Pi: RP2350 datasheet and "Hardware design with RP2350".
- FTDI: FT4232H datasheet; OpenOCD's `ftdi` SWD notes.
- [atopile](https://github.com/atopile/atopile) and its [packages](https://github.com/atopile/packages).
