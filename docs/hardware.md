# Hardware design notes

Background on the main design decisions. For the overview see the [README](../README.md).

## Block diagram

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

## Key components

| Ref | Part | Function | LCSC |
|---|---|---|---|
| U1 | ESP32-S3-WROOM-1-N16R8 | MCU module | [C2913202](https://www.lcsc.com/product-detail/C2913202.html) |
| U2 | AP63203WU-7 | 3.3 V 2 A buck | [C780769](https://www.lcsc.com/product-detail/C780769.html) |
| U3 | HT7550-1 | 5 V LDO | [C16106](https://www.lcsc.com/product-detail/C16106.html) |
| U4 | USBLC6-2SC6 | USB ESD | [C2687116](https://www.lcsc.com/product-detail/C2687116.html) |
| U5 | 74AHCT245PW | LED data buffer | [C173388](https://www.lcsc.com/product-detail/C173388.html) |
| Q1, Q3 | SiSS27DN | Input switch | [C506609](https://www.lcsc.com/product-detail/C506609.html) |
| Q2 | AO3401A | SD supply switch | [C15127](https://www.lcsc.com/product-detail/C15127.html) |
| Q4 | MMBT5401 | Over-voltage trip | [C8326](https://www.lcsc.com/product-detail/C8326.html) |
| D1, D2 | SS34 | Diode-OR | [C8678](https://www.lcsc.com/product-detail/C8678.html) |
| D3 | SMAJ15A | Input TVS | [C908769](https://www.lcsc.com/product-detail/C908769.html) |
| D5–D8 | H5VLD3B | LED data ESD | [C20615805](https://www.lcsc.com/product-detail/C20615805.html) |
| F1 | Littelfuse 0451002 | 2 A fast fuse | [C99547](https://www.lcsc.com/product-detail/C99547.html) |
| J2 | HRO TYPE-C-31-M-12 | USB-C | [C165948](https://www.lcsc.com/product-detail/C165948.html) |
| J7 | Hroparts TF-01A | microSD (push-push) | [C91145](https://www.lcsc.com/product-detail/C91145.html) |
| J1, J3–J6 | WJ500V-5.08-2P | Screw terminals | [C8465](https://www.lcsc.com/product-detail/C8465.html) |

Full BOM: [`production/bom.csv`](../production/bom.csv). Datasheets are on each LCSC page.

## Input protection

Everything passes through **F1** (2 A fast, soldered: replace after a fault), then **Q1/Q3**,
two SiSS27DN P-FETs back-to-back with a common source.

| Fault | What happens |
|---|---|
| Reverse polarity | Q1's body diode blocks and the gates stay off. Nothing past the switch sees reverse voltage. |
| Over-voltage (> ~16 V) | D10 + Q4 pull both gates to the source and Q3's body diode blocks. A 24 V supply is cut off instead of burning the TVS. Trip point is ~14.9–17 V over tolerances. |
| Fast surge | D3 (SMAJ15A) clamps after the switch. D9 clamps the FET gate-source voltage. |

- **Keep the input ≤ 13 V.** Between ~14 V and the trip point the switch can sit partly on.
- **30 V is the absolute maximum.** Above that only the fuse protects Q1/Q3.
- **Hot-plugging** into the 100 µF bulk cap uses ~20–25 % of F1's I²t. Fine occasionally,
  but avoid doing it repeatedly.

## Supply rails

VIN and USB VBUS are combined by two SS34 Schottkys into **VSYS**, which feeds:

- **+3V3:** AP63203 buck, 2 A.
- **+5V:** HT7550 LDO, for the level shifter only.

The board draws ~0.5 A at most; the LED strips are powered externally.

**C2** (buck input) is a 10 µF **50 V** 1206: little DC-bias loss at 12 V, while total VSYS
capacitance stays ~11 µF at 5 V, close to the USB 10 µF plug-in limit.

### Diode-bypass jumpers JP1 / JP2

Open by default. Shorting one removes that diode's ~0.35 V drop (a full 5 V for the LDO), but
also its reverse-current isolation.

| Jumper | Bypasses | Short it only if… | Risk |
|---|---|---|---|
| JP1 | D1 (VIN) | you accept VSYS appearing on J1 when on USB | Back-powers whatever is on J1; IO6 reads a phantom ~4.6 V |
| JP2 | D2 (USB) | VIN can never exceed ~5 V with USB plugged in | 12 V VIN feeds back into the USB host and IO7 |

**Never short both.**

## USB

- **U4** sits right behind the connector and is flow-through: the pair can only reach U1
  through the clamp. Its rail pin is on +3V3 (on VBUS, the S3's D+ pull-up leaked through it
  and held VBUS at ~2.7 V).
- U4 → U1 is a top-layer pair (0.25 mm, 0.6 mm pitch) over solid GND, no vias, through 0 Ω
  R22/R23 and not-fitted C19/C20 footprints for EMI tuning.
- **R3** (2.2 k) holds VBUS near 0 V against D2's reverse leakage while running from VIN.

## LED outputs

- **74AHCT245** on +5V, with TTL inputs (VIH 2.0 V), so 3.3 V drive switches it cleanly.
- On 5 V VIN or USB only, VSYS ≈ 4.65 V and the LDO drops out to ~4.55 V, right at the
  AHCT's 4.5 V minimum. From 6 V VIN up it regulates cleanly.
- J3–J6 are DATA + GND only. **Never connect strip power to a DATA pin**: it destroys that
  channel's clamp and buffer.

## microSD

- SD_VDD is switched by **Q2** (AO3401A). C16 sets a ~2 ms soft start (~25 mA inrush), C21
  holds Q2 off while +3V3 ramps, R24 discharges SD_VDD when off.
- The slot is flush with the right board edge; leave room for the card to eject.

## PCB

| | |
|---|---|
| Size | 78 × 60 mm, 4 × M3 holes (3.6 mm copper keep-out) |
| Stackup | JLC04161H-7628, 1.6 mm: 1 oz outer, 0.5 oz inner, 0.21 mm prepreg |
| Layers | F.Cu signals · In1 solid GND · In2 solid +3V3 · B.Cu signals |
| Rules | 0.15 mm min track/space (0.25 / 0.2 mm default), 0.6/0.3 mm vias, 0.3 mm to edge |
| USB pair | 0.25 mm / 0.35 mm gap ≈ 90 Ω differential on this stackup |

- **Antenna:** overhangs a 20 × 6 mm notch with a GND via fence (1.2 mm pitch) around it.
  Don't mount the board with metal against that edge.
- **Under the module:** a top-layer track keep-out keeps the copper solid GND, per Espressif's
  guidelines.
- Routed by hand. The buck input loop (C2/C3 → U2) is kept tight.

## Test points

1 mm SMD pads, from GND up through the power path.

| TP | Net | |
|---|---|---|
| TP1 | GND | |
| TP2 | VIN_IN | input, before the fuse |
| TP3 | VIN_F | after the fuse |
| TP4 | VIN | after Q1/Q3 |
| TP5 | VSYS | diode-OR rail |
| TP6 | VBUS | USB 5 V |
| TP7 | +5V | LDO output |
| TP8 | +3V3 | buck output |
| TP9 | SD_VDD | switched SD supply |

## Bring-up checklist

- [ ] Continuity U4 pin 1 ↔ 6 and 3 ↔ 4 (USBLC6 pass-through; the UMW second source's
      datasheet doesn't show it).
- [ ] microSD card-detect polarity.
- [ ] VBUS stays below the IO7 threshold when running from VIN on a warm board.

## ERC

Expected warnings only: 4 `pin_to_pin` on U5's unused, tied-low A5–A8 inputs, 2
`same_local_global_label` (GND, +3V3) and 2 `lib_symbol_mismatch` on JP1/JP2.
