# ShieldLED ESP32-S3 Reference Board

**ESP32-S3 controller for addressable LED strips: four channels, 5–12 V input, microSD and USB-C.**

![ShieldLED ESP32-S3 Reference Board](docs/images/pcb-3d-iso.png)

The board drives four WS2812/WS2811 strips from an ESP32-S3 with buffered 5 V data lines.
It's protected against reverse polarity and over-voltage, and can be powered from the input
terminal or from USB. The design is in KiCad 10 and uses only JLCPCB/LCSC parts, so it can
be ordered fully assembled.

## Features

- **ESP32-S3-WROOM-1-N16R8**: Wi-Fi + BLE, 16 MB flash, 8 MB PSRAM
- **4 LED outputs** with 5 V level shifting and ESD protection
- **5–12 V DC input** with fuse, reverse-polarity and over-voltage protection
- **USB-C** for flashing, serial console and JTAG debugging; can also power the logic
- **microSD** (4-bit SDMMC) with switched card power and card detect
- **Expansion:** I²C (Qwiic/Grove pinout), UART, 6 GPIOs, power headers
- **78 × 60 mm**, 4-layer, M3 mounting holes

| Top | Bottom |
|---|---|
| ![Top](docs/images/pcb-3d-top.png) | ![Bottom](docs/images/pcb-3d-bottom.png) |

## Specifications

| | |
|---|---|
| Input voltage | 5–12 V DC (13 V max. recommended, 30 V absolute max.) |
| Over-voltage cut-off | ~16 V |
| Logic current | ~0.5 A max. (strips are powered separately) |
| LED data | 5 V TTL, 100 Ω series |
| USB | USB 2.0 Full-Speed, native ESP32-S3 USB |
| PCB | 78 × 60 mm, 4 layers, 1.6 mm |

## Connectors

| Ref | Connector | Pinout |
|---|---|---|
| J1 | Power input | V+, GND |
| J3–J6 | LED outputs 1–4 | DATA, GND |
| J2 | USB-C | — |
| J7 | microSD | — |
| J8 | UART0 | GND, RX, TX |
| J9 | I²C | GND, 3V3, SCL, SDA |
| J10 | GPIO | IO21, IO47, IO48 |
| J11 | GPIO | IO15, IO16, IO8 |
| J12, J13 | Power | GND, 3V3, 5V |

The LED strips need their own power supply. The terminals carry data and ground only.

## GPIO map

| Function | GPIO | | Function | GPIO |
|---|---|---|---|---|
| LED out 1–4 | IO9, IO10, IO11, IO12 | | SD CLK / CMD | IO40 / IO41 |
| LED output enable | IO13 (low = on) | | SD D0–D3 | IO39, IO38, IO2, IO42 |
| Status LED | IO5 | | SD card detect | IO1 |
| BOOT button | IO0 | | SD card power | IO14 (low = on) |
| User button | IO4 | | I²C SCL / SDA | IO17 / IO18 |
| VIN sense (ADC) | IO6 | | UART TX / RX | IO43 / IO44 |
| VBUS sense | IO7 | | USB D− / D+ | IO19 / IO20 |

Reserved: IO35–IO37 (PSRAM), IO3/IO45/IO46 (strapping).

## Getting started

1. Connect USB-C and flash with ESP-IDF: `idf.py -p /dev/ttyACM0 flash monitor`.
2. Power the board from J1 (5–12 V), and the strips from their own supply.
3. Pull IO13 low in firmware to enable the LED outputs.

If USB stops responding, hold **BOOT** and press **RESET** to enter download mode.

Read the [firmware notes](docs/firmware.md) before writing firmware: they cover sequencing
rules for the LED outputs and the SD card power.

## Documentation

| | |
|---|---|
| [Firmware notes](docs/firmware.md) | Flashing, eFuses, LED enable, sensing, microSD |
| [Hardware design notes](docs/hardware.md) | Block diagram, components, protection, power, PCB, test points |
| [Manufacturing](docs/manufacturing.md) | JLCPCB ordering checklist and rotation offsets |
| [Schematic (PDF)](schematic.pdf) | Full schematic |
| [Assembly drawing (PDF)](assembly_top.pdf) | Top-side placement |

### Schematic

![Schematic](docs/images/schematic.png)

### PCB layers

| Top | Bottom (mirrored) |
|---|---|
| ![Top copper](docs/images/pcb-top.png) | ![Bottom copper](docs/images/pcb-bottom.png) |
| **In1: GND** | **In2: +3V3** |
| ![In1](docs/images/pcb-In1.png) | ![In2](docs/images/pcb-In2.png) |

## Repository

```
esp32controller.kicad_*   KiCad 10 project
Libraries/                Symbols, footprints and 3D models used by the design
production/               JLCPCB gerbers, BOM and placement files
docs/                     Documentation and images
```

The footprints use KiCad's stock 3D models through `${KICAD9_3DMODEL_DIR}`. If parts are
missing in the 3D viewer, point that variable at your KiCad 3D model directory.

## License

Hardware design: [CERN-OHL-P-2.0](LICENSE).

Third-party library parts keep their own licenses. See
[`Libraries/footprints/ATTRIBUTION.txt`](Libraries/footprints/ATTRIBUTION.txt).
