# ShieldLED S1: ESP32-S3 WS2812 LED Controller

An open-hardware 4-channel addressable-LED controller built around the ESP32-S3-WROOM-1-N16R8
(16 MB flash, 8 MB octal PSRAM). It drives WS2812/WS2811 strips with buffered 5 V data,
takes 5–12 V DC with reverse-polarity and over-voltage protection, and has a microSD slot
and native USB-C for flashing, console and JTAG debugging.

Designed in KiCad 10. Every part comes from the JLCPCB/LCSC catalog, so the board can be
ordered fully assembled.

> [!WARNING]
> **Rev 1.1 doesn't pass DRC right now. Don't order from `production/` until this is fixed.**
> The terminal blocks J1 and J3–J6 were rotated by 180° and the tracks were not rerouted.
> As a result, VIN_IN and LED_DATA1–4 short to GND at the terminals (10 shorts and 5
> unconnected items). The gerbers in `production/esp32controller.zip` include these shorts.

![3D render, isometric](docs/images/pcb-3d-iso.png)

| Top | Bottom |
|---|---|
| ![3D render, top](docs/images/pcb-3d-top.png) | ![3D render, bottom](docs/images/pcb-3d-bottom.png) |

## Specifications

| | |
|---|---|
| MCU | ESP32-S3-WROOM-1-N16R8: dual-core Xtensa LX7 @ 240 MHz, Wi-Fi 4 + BLE 5, 16 MB flash, 8 MB octal PSRAM, PCB antenna |
| Input | 5–12 V DC on a 2-pin 5.08 mm screw terminal (13 V recommended max., ~16 V over-voltage cut-off, 30 V absolute max.) |
| Alternate supply | USB-C 5 V (logic only, 500 mA default USB current) |
| LED outputs | 4 × WS2812/WS2811 data, 5 V TTL (74AHCT245), 100 Ω series + ESD clamp per channel. Strips are powered from their own supply |
| Storage | microSD, SDMMC 4-bit, push-push socket, switched card supply, card detect |
| USB | USB-C, USB 2.0 Full-Speed to the S3's native USB (USB-Serial-JTAG), ESD protected |
| User I/O | RESET, BOOT and user buttons, status LED, I²C (Qwiic/Grove pin order), UART0, 6 spare GPIOs, power breakouts |
| Protection | 2 A fuse, back-to-back P-FET reverse-polarity and over-voltage switch, SMAJ15A TVS, USB ESD array, per-channel ESD clamps |
| PCB | 78 × 60 mm, 4 layers (JLC04161H-7628, 1.6 mm), 4 × M3 mounting holes |
| Logic draw | ~0.5 A max. (3.3 V buck + 5 V LDO) |

## Schematic

![Schematic](docs/images/schematic.png)

Full-resolution PDF: [`schematic.pdf`](schematic.pdf). Assembly drawing:
[`assembly_top.pdf`](assembly_top.pdf).

### Block diagram

```mermaid
flowchart LR
    J1["J1<br/>5–12 V in"] --> F1["F1<br/>2 A fuse"] --> SW["Q1/Q3<br/>reverse-polarity +<br/>over-voltage switch"] --> VIN((VIN))
    VIN --> D1["D1 SS34"] --> VSYS((VSYS))
    USB["J2 USB-C"] -->|VBUS| D2["D2 SS34"] --> VSYS
    VSYS --> BUCK["U2 AP63203<br/>3.3 V 2 A buck"] --> V33((+3V3))
    VSYS --> LDO["U3 HT7550<br/>5 V LDO"] --> V5((+5V))
    V33 --> MCU["U1 ESP32-S3-WROOM-1"]
    USB -->|"D+/D− via U4 ESD"| MCU
    MCU -->|"IO9–IO12"| LS["U5 74AHCT245<br/>3.3 V → 5 V"]
    V5 --> LS
    LS --> OUT["J3–J6<br/>LED DATA 1–4"]
    MCU -->|SDMMC 4-bit| SD["J7 microSD"]
    V33 --> QSD["Q2 card<br/>power switch"] --> SD
```

## PCB

| Top (F.Cu) | Bottom (B.Cu, mirrored) |
|---|---|
| ![Top copper](docs/images/pcb-top.png) | ![Bottom copper](docs/images/pcb-bottom.png) |

| In1 (solid GND) | In2 (solid +3V3) |
|---|---|
| ![Inner layer 1](docs/images/pcb-In1.png) | ![Inner layer 2](docs/images/pcb-In2.png) |

Stackup: JLC04161H-7628 (1 oz outer, 0.5 oz inner, 0.21 mm prepreg). In1 is a solid GND
plane and In2 a solid +3V3 plane. Signals run on the outer layers, so every signal has a
continuous reference. On this stackup the USB pair (0.25 mm tracks, 0.35 mm gap) is about
90 Ω differential.

Design rules: 0.15 mm minimum track/space (default 0.25 mm track, 0.2 mm clearance),
0.6/0.3 mm vias, 0.3 mm copper-to-edge.

## Key components

| Ref | Part | Function | LCSC |
|---|---|---|---|
| U1 | ESP32-S3-WROOM-1-N16R8 | MCU module | [C2913202](https://www.lcsc.com/product-detail/C2913202.html) |
| U2 | Diodes AP63203WU-7 | 3.3 V 2 A synchronous buck | [C780769](https://www.lcsc.com/product-detail/C780769.html) |
| U3 | Holtek HT7550-1 | 5 V LDO (level-shifter supply) | [C16106](https://www.lcsc.com/product-detail/C16106.html) |
| U4 | USBLC6-2SC6 | USB ESD protection | [C2687116](https://www.lcsc.com/product-detail/C2687116.html) |
| U5 | 74AHCT245PW | 3.3 V → 5 V LED data buffer | [C173388](https://www.lcsc.com/product-detail/C173388.html) |
| Q1, Q3 | Vishay SiSS27DN | Back-to-back P-FET input switch | [C506609](https://www.lcsc.com/product-detail/C506609.html) |
| Q2 | AO3401A | microSD supply switch | [C15127](https://www.lcsc.com/product-detail/C15127.html) |
| Q4 | MMBT5401 | Over-voltage trip | [C8326](https://www.lcsc.com/product-detail/C8326.html) |
| D1, D2 | SS34 | VIN / USB diode-OR | [C8678](https://www.lcsc.com/product-detail/C8678.html) |
| D3 | SMAJ15A | Input TVS | [C908769](https://www.lcsc.com/product-detail/C908769.html) |
| D5–D8 | H5VLD3B | LED data ESD clamps | [C20615805](https://www.lcsc.com/product-detail/C20615805.html) |
| F1 | Littelfuse 0451002 | 2 A fast fuse | [C99547](https://www.lcsc.com/product-detail/C99547.html) |
| J2 | HRO TYPE-C-31-M-12 | USB-C receptacle | [C165948](https://www.lcsc.com/product-detail/C165948.html) |
| J7 | Hroparts TF-01A | microSD socket (push-push) | [C91145](https://www.lcsc.com/product-detail/C91145.html) |
| J1, J3–J6 | WJ500V-5.08-2P | Screw terminals | [C8465](https://www.lcsc.com/product-detail/C8465.html) |

The full BOM with LCSC part numbers is in [`production/bom.csv`](production/bom.csv).
Datasheets are linked from each part's LCSC page.

## Connectors

| Ref | Connector | Pins |
|---|---|---|
| J1 | Power in, 5.08 mm terminal | V+ (5–12 V), GND |
| J2 | USB-C | USB 2.0 FS to IO19/IO20; 5.1 kΩ CC pull-downs |
| J3–J6 | LED OUT 1–4, 5.08 mm terminals | DATA, GND |
| J7 | microSD | SDMMC 4-bit |
| J8 | UART0, 3-pin 2.54 mm (not fitted) | 1 GND, 2 RXD0 (IO44), 3 TXD0 (IO43) |
| J9 | I²C, 4-pin 2.54 mm (not fitted) | 1 GND, 2 +3V3, 3 SCL (IO17), 4 SDA (IO18); 4.7 kΩ pull-ups on board |
| J10 | GPIO, 3-pin (not fitted) | IO21, IO47, IO48 |
| J11 | GPIO, 3-pin (not fitted) | IO15, IO16, IO8 |
| J12, J13 | Power, 3-pin (not fitted) | 1 GND, 2 +3V3, 3 +5V |

## GPIO map

| Function | GPIO | Notes |
|---|---|---|
| LED OUT 1 (J3) | IO9 | |
| LED OUT 2 (J4) | IO10 | |
| LED OUT 3 (J5) | IO11 | |
| LED OUT 4 (J6) | IO12 | |
| LED outputs enable | IO13 | low = on |
| Status LED | IO5 | active high |
| BOOT | IO0 | strapping pin |
| User button | IO4 | active low |
| VIN sense | IO6 | ADC1, VIN / 11 |
| VBUS sense | IO7 | high = USB host present |
| USB D− | IO19 | |
| USB D+ | IO20 | |
| SD CLK | IO40 | |
| SD CMD | IO41 | |
| SD D0 | IO39 | |
| SD D1 | IO38 | |
| SD D2 | IO2 | |
| SD D3 | IO42 | |
| SD card detect | IO1 | expected low = card inserted; 10k pull-up |
| SD card power | IO14 | low = on |
| I2C SCL (J9) | IO17 | |
| I2C SDA (J9) | IO18 | |
| UART TXD0 (J8) | IO43 | |
| UART RXD0 (J8) | IO44 | |
| GPIO (J10) | IO21 | digital only |
| GPIO (J10) | IO47 | digital only |
| GPIO (J10) | IO48 | digital only |
| GPIO (J11) | IO15 | ADC2 |
| GPIO (J11) | IO16 | ADC2 |
| GPIO (J11) | IO8 | ADC1 |

Unavailable: IO35–IO37 (octal PSRAM), IO3/IO45/IO46 (strapping pins, left open on
purpose), IO19/IO20 (USB). IO39–IO42 double as the pin-JTAG pins; debug over USB-JTAG
instead.

## Test points

1 mm SMD pads (`TestPoint_Pad_D1.0mm`), ordered high voltage to low (GND first):

| TP | Net | What it is |
|---|---|---|
| TP1 | GND | ground |
| TP2 | VIN_IN | 5–12 V input, before the fuse |
| TP3 | VIN_F | 5–12 V, after the fuse |
| TP4 | VIN | 5–12 V switched rail (after Q1/Q3) |
| TP5 | VSYS | diode-OR system rail (VIN or USB) |
| TP6 | VBUS | USB 5 V |
| TP7 | +5V | 5 V LDO output |
| TP8 | +3V3 | 3.3 V buck output |
| TP9 | SD_VDD | switched SD-card supply |

## Firmware notes

Firmware has to follow a few rules for this hardware.

### Flashing and recovery

- Flash over USB: `idf.py -p /dev/ttyACM0 flash monitor`. The USB-Serial-JTAG resets the
  chip into download mode by itself; no buttons needed.
- If firmware takes over IO19/IO20 (e.g. TinyUSB device mode), disables the USB-Serial-JTAG
  or crashes early, hold **BOOT** and press **RESET** to enter download mode. Unplugging USB
  does not reset the board while J1 is powered.
- UART0 is on the J8 pin header (3.3 V, 115200 baud). The ROM boot log appears there, and it
  is a flashing path if USB is unusable.
- eFuses: do **not** burn `STRAP_JTAG_SEL` (IO3 floats and would then pick the JTAG source)
  or any VDD_SPI / flash-voltage fuse (the N16R8 runs flash and PSRAM at 3.3 V; IO45 has an
  internal pull-down, which selects 3.3 V).
- **Burn `DIS_USB_OTG_DOWNLOAD_MODE`** on production boards. USB-OTG download mode drives
  GPIO40 (SD CLK) high and GPIO38/39 low while IO14 is an input (card supply off), which
  back-powers the card through CLK. Flashing over USB-Serial-JTAG is unaffected.
- PSRAM: set `CONFIG_SPIRAM_MODE_OCT`.

### USB

- **VBUS sense = IO7** (22k/33k divider: 3.0 V with VBUS at 5 V). The board is self-powered
  from J1, so a device stack must watch VBUS: with TinyUSB set `self_powered = true` and
  `vbus_monitor_io = 7`, and only attach (enable the D+ pull-up) while IO7 is high. Until
  firmware runs, the ROM's USB-Serial-JTAG keeps the D+ pull-up on regardless.

### LED outputs

- Data on IO9–IO12 (RMT / `led_strip`), buffered to 5 V by U5 (non-inverting).
- **5 V output level:** U5's data outputs swing to the +5 V rail, which only reaches a full
  5 V when the terminal supply is **≥ 5.5 V** (the SS34 drop + LDO dropout eat the rest). At
  5 V in or on USB-only power it sags to ~4.5 V, which still clears the WS2812B's 0.7·VDD
  (≈3.5 V) input-high threshold. If you need a full 5 V signal at the strip, feed ≥ 5.5 V at
  the terminal.
- **IO13 = output enable, active low.** R19 pulls it high, so the outputs are off (high-Z,
  held low by RN3) from reset until firmware enables them. Drive IO13 low only while VIN is
  present, and back high as soon as VIN drops: on USB-only power U5 is still powered but
  the strips are not, and driving their data inputs back-powers them through the input clamp.
- **VIN sense = IO6 (ADC1 channel 5)**, divider 100k/10k: V(IO6) = VIN / 11 (12 V → 1.09 V).
  Use `ADC_ATTEN_DB_12` (ESP-IDF ≥ 5.2; `ADC_ATTEN_DB_11` before that) with the calibration
  driver. Treat VIN as present above **4.3 V** (0.39 V at the pin): on USB-only power, D1's
  reverse leakage can lift an unloaded VIN to a few volts on a hot board. The 100 nF filter
  gives ~1 ms of lag. ADC1 is unaffected by Wi-Fi.

### microSD

- Slot config: `width = 4`, `clk = 40`, `cmd = 41`, `d0 = 39`, `d1 = 38`, `d2 = 2`,
  `d3 = 42`, `cd = 1`, `wp = GPIO_NUM_NC`. The GPIO matrix routes SDMMC on the S3.
- Pull-ups: 10k on CMD and D0–D3, to the switched card supply. The internal pull-up flag
  isn't needed. CLK and CMD have 22 Ω series resistors at the module.
- **Card detect (IO1) is expected active low**: low = card inserted (the socket's detect
  contact closes to its grounded shell; the TF-01A drawing does not document the switch, so
  confirm the polarity on the first board and flip it in firmware if needed; 10k pull-up to
  +3V3, no RC). Debounce it in software (~50–100 ms).
- **Card power = IO14, active low** (Q2). R20 and C21 keep it off from reset, including
  while +3V3 ramps; R24 (10k) discharges the card supply when it's off (τ ≈ 0.15 s).
  - At boot, keep IO14 high for **≥ 250 ms** before the first power-on, so the supply has
    been below 0.5 V long enough for a clean card reset.
  - Power-up: card detected → IO14 low → wait **≥ 20 ms** (≈ 4–6 ms gate delay, then a
    ≈ 2 ms ramp with ~25 mA inrush, so +3V3 doesn't dip) → init the host and mount.
  - Power-down (unmount, removal, sleep): unmount, deinit the host, set CLK/CMD/D0–D3 to
    inputs with no pull, then IO14 high (or input). Wait ≥ 250 ms before powering it again.
  - Never drive the SD pins while the card supply is off: it back-powers the card through
    its input diodes.
- Start at 20 MHz (`SDMMC_FREQ_DEFAULT`) and validate 40 MHz (`SDMMC_FREQ_HIGHSPEED`) on
  the finished board.

### Buttons, LED, power

- BOOT (SW2) = IO0 and the user button (SW3) = IO4: active low, 10k pull-ups, no RC;
  debounce in software. IO0 is a strapping pin: holding it during reset selects download
  mode.
- Status LED = IO5, active high (1 kΩ, ~1.4 mA).
- On USB-only power the whole logic side runs; the 5.1k CC resistors ask for the default
  500 mA, so keep Wi-Fi TX peaks plus the SD card within that.

## Hardware design notes

### Power input and protection

- **Fuse:** F1 (Littelfuse 0451002, 2 A fast, soldered) is in series with everything. A
  short on the board opens it, and it has to be replaced after a fault.
- **Input switch:** Q1 and Q3 (SiSS27DN, 30 V, ≤ 9 mΩ at −4.5 V gate drive) sit
  back-to-back with a common source.
  - **Reverse polarity:** Q1's body diode blocks it and the gates stay off, so nothing past
    the switch (TVS D3, C1, the strips) sees reverse voltage, whatever the supply's current
    limit.
  - **Over-voltage:** above ~16 V (D10 15 V zener + Q4's V_BE + the R25/R26 divider drop;
    roughly 14.9–17 V over tolerances) Q4 pulls both gates to the source and Q3's body diode
    blocks. A 24 V supply plugged in by mistake is cut off instead of burning D3, which
    starts conducting at 16.7 V, so there is no margin at the top of the trip range. Keep
    the input at 13 V or less: between ~14 V and the trip point the switch can sit partly on.
  - D9 (15 V zener) clamps the FETs' gate-source voltage; D3 (SMAJ15A) after the switch
    clamps fast surges. **30 V is the absolute maximum input**: Q1/Q3 are 30 V parts, and
    above that only the fuse protects them.
- **Hot-plugging:** plugging a live supply into the 100 µF bulk cap gives an estimated
  ~0.1–0.13 A²s surge (≈20–25 % of F1's 0.53 A²s melting I²t). It won't blow the fuse, but it
  is at the usual 20 % repeated-pulse derating guideline, so avoid hot-plugging often. C1
  (bulk) sits on VIN, after Q1/Q3.
- **Board current:** the strips are powered externally, so the board only carries its own
  logic (~0.5 A max.). F1's 2 A rating is well above that, and Q1/Q3 dissipate well under
  their rating.

### Supply rails

- **Diode-OR:** two SS34 Schottkys combine VIN and USB VBUS into VSYS, which feeds the
  AP63203 buck (3.3 V, 2 A) and the HT7550 LDO (5 V, level shifter only).
- **Diode-bypass jumpers JP1 / JP2 (open by default):** JP1 bridges VIN↔VSYS across D1 and
  JP2 bridges VBUS↔VSYS across D2. With the pads open, the SS34 diodes give the diode-OR and
  its reverse-current isolation. Shorting one removes that path's ~0.35 V drop, so a 5 V VIN
  or USB delivers a full ~5 V to the HT7550 and level shifter, but you lose that path's
  isolation:
  - **JP2 (USB):** short it only if VIN can never rise above ~5 V while a USB cable is
    plugged in. With JP2 shorted, a 12 V VIN feeds straight back onto the USB VBUS pin (the
    R27/R28 divider puts it on IO7 and U4 clamps it), which can damage the ESP32 or the USB
    host.
  - **JP1 (VIN):** short it only if you accept that on USB-only power VSYS (≈4.6 V) appears
    on the VIN terminal, back-powering whatever is on J1, and the VIN-sense divider (IO6)
    reads a phantom ~4.6 V, enough to cross the firmware's "VIN present" threshold.
    Reverse-polarity and over-voltage protection are unaffected.
  - **Never short both at once**: that ties VIN and VBUS together with no diode at all.
- **Buck input cap vs USB:** C2 is a 10 µF **50 V** 1206. The high voltage rating means
  little DC-bias loss, so it keeps most of its capacitance at 12 V for the buck. At USB's
  5 V, VSYS capacitance stays about 11 µF, close to USB's 10 µF plug-in limit.

### USB

- U4 (USBLC6-2SC6) sits right behind the USB-C pads and is flow-through: the connector side
  and the module side are separate nets, so the pair can only reach U1 through the clamp.
- U4 → U1 is routed as a parallel top-layer pair (0.25 mm, 0.6 mm pitch) over the In1 GND
  plane with no vias, through 0 Ω series resistors (R22/R23) and not-fitted shunt cap
  footprints (C19/C20) at the module for EMI tuning.
- U4's rail pin is on +3V3, not VBUS: on VBUS, the S3's default D+ pull-up leaked through
  the clamp diode and held VBUS at ~2.7 V, which stops USB-C sources from turning VBUS on.
- R3 (2.2 k) holds VBUS near 0 V against D2's reverse leakage while running from VIN. The
  SS34 leaks more than a small Schottky, so verify VBUS stays below the IO7 threshold on a
  hot board.

### LED outputs

- 74AHCT245 (8-channel transceiver, 4 channels used) on the +5 V LDO rail, with
  TTL-compatible inputs (VIH 2.0 V), so the 3.3 V drive from the S3 switches it cleanly and
  the outputs swing to 5 V for the strips.
- With the SS34 diode-OR both sources drop ~0.35 V, so on USB-only power or 5 V VIN,
  VSYS ≈ 4.65 V and the LDO drops out to ~4.55 V, right at the AHCT's 4.5 V minimum. On
  6 V+ VIN it regulates cleanly to 5 V.
- J3–J6 carry DATA and GND only; the strips are powered from their own supply. **Never put
  the strip supply on a DATA pin**: it destroys that channel's ESD clamp and level-shifter
  output.

### microSD

- The card supply (SD_VDD) comes through Q2 (AO3401A). C16 (gate-drain) sets a ~2 ms
  turn-on ramp (~25 mA inrush); C21 (gate-source, 1 µF) keeps Q2 off while +3V3 ramps up;
  R24 bleeds SD_VDD down when off.
- The socket (TF-01A, push-push) has its slot flush with the right board edge: leave room
  there for the card, which sticks out a few mm when released.

### RF and layout

- **Antenna:** the module's antenna hangs over a 20 × 6 mm notch in the board edge, so there
  is no board material under it. A GND via fence (1.2 mm pitch) runs along both sides and
  the top of the keep-out. Don't mount the board with metal right against that edge.
- **Under the module:** a top-layer track keep-out inside the ESP32's pad ring keeps the
  copper there solid GND (Espressif guideline).
- **Mounting holes:** 3.6 mm copper keep-out on all layers, so screws and standoffs touch no
  copper.
- Routing is done by hand, including GND stitching and fan-out vias. The buck input loop
  (C3/C2 onto U2 IN/GND) is placed tight to the buck.

## Manufacturing (JLCPCB)

The `production/` folder is the JLCPCB upload set, generated with the
[Fabrication Toolkit](https://github.com/bennymeg/Fabrication-Toolkit) plugin
(options in `fabrication-toolkit-options.json`):

- `esp32controller.zip`: gerbers and drill files
- `bom.csv`, `positions.csv` (CPL), `designators.csv`, `netlist.ipc`

Not-fitted footprints (C19/C20, marked DNP) and the test pads TP1–TP9 are left out of the
BOM and placement. Before you order:

1. **Select the JLC04161H-7628 stackup.** The USB impedance depends on it.
2. **Rotations are corrected in the schematic, not hand-edited in the CPL.** KiCad's
   footprint 0° and JLC's EasyEDA footprint 0° differ for some packages, so those symbols
   carry an `FT Rotation Offset` field (positive = counter-clockwise), which the toolkit
   reads when it writes `positions.csv`:

   | Footprint | Offset | Parts |
   |---|---|---|
   | `SOT-23` | 180° | Q2, Q4 |
   | `SOT-89-3` | 180° | U3 |
   | `TSOT-23-6` | 90° | U2 |
   | `SOT-23-6` | 90° | U4 |
   | `TSSOP-20` | 270° | U5 |
   | `R_Array_Convex_4x0603` | 90° | RN1–RN3 |
   | `Diodes_PowerDI3333-8` | 270° | Q1, Q3 |

   J2 (USB-C, `0,1.571`) and U1 (ESP32 module, `0,-3.635`) also carry an
   `FT Position Offset` (mm, footprint frame), because their EasyEDA origin is not where the
   KiCad anchor is. Keep **AUTO TRANSLATE off** in the toolkit. Check the placement preview
   before paying.
3. **U1's thermal pad has 12 open 0.3 mm plated holes.** They are pads, not vias, so via
   tenting does not cover them; expect some solder wicking during reflow. Via-in-pad filling
   avoids it at extra cost.
4. **Edge clearance:** the edge connectors (J1–J7) and U1 (over the antenna notch) sit on
   the outline. Order with edge rails. Four fiducials (FID1–FID4) are on the board.
5. **Through-hole parts:** J1, J3–J6 and SW1–SW3. Either add them to JLC's THT assembly or
   remove them from the BOM and hand-solder them.
6. Several parts are Extended types (including the ESP32-S3 module and the terminal
   blocks), each with a small setup fee.

### First-board checks

- Continuity U4 pin 1 ↔ 6 and pin 3 ↔ 4. The design relies on the USBLC6's internal
  pass-through, which ST documents; the UMW second source's datasheet doesn't show it.
- microSD card-detect polarity (see [microSD](#microsd)).
- VBUS stays below the IO7 threshold when powered from VIN on a warm board.

## Design verification

- **ERC:** 4 expected `pin_to_pin` warnings on U5's unused A5–A8 inputs (tied low; with
  DIR = +5 V they are inputs), 2 `same_local_global_label` warnings (GND, +3V3) and 2
  `lib_symbol_mismatch` warnings on JP1/JP2.
- **DRC:** currently fails at the terminal blocks (see the warning at the top). Schematic
  parity is clean.

## Repository layout

| Path | Contents |
|---|---|
| `esp32controller.kicad_pro` / `.kicad_sch` / `.kicad_pcb` | KiCad 10 project |
| `Libraries/symbols`, `Libraries/footprints` | Symbols, footprints and 3D models used by the design, wired in via `sym-lib-table` and `fp-lib-table`. Origins and licenses: [`ATTRIBUTION.txt`](Libraries/footprints/ATTRIBUTION.txt) |
| `production/` | JLCPCB fabrication and assembly files |
| `schematic.pdf`, `assembly_top.pdf` | Schematic and top assembly drawing |
| `docs/images/` | Renders used in this README |

Most footprints use the stock KiCad library 3D models through `${KICAD9_3DMODEL_DIR}`.
If the 3D viewer shows parts missing, point that path variable at your KiCad 3D model
directory (*Preferences → Configure Paths*). The solder-jumper footprint (JP1/JP2)
comes from KiCad's global `Jumper` library.

## License

The hardware design is released under the
[CERN Open Hardware Licence Version 2 – Permissive](LICENSE) (CERN-OHL-P-2.0).

Third-party library parts keep their own licenses. KiCad library parts are under the KiCad
Libraries License (CC BY-SA 4.0 with a design exception). Some footprints and 3D models were
downloaded from LCSC/EasyEDA and carry no explicit license. See
[`Libraries/footprints/ATTRIBUTION.txt`](Libraries/footprints/ATTRIBUTION.txt).
