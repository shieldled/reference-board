# Manufacturing (JLCPCB)

`production/` is the JLCPCB upload set, generated with the
[Fabrication Toolkit](https://github.com/bennymeg/Fabrication-Toolkit) plugin (settings in
`fabrication-toolkit-options.json`).

| File | Use |
|---|---|
| `esp32controller.zip` | Gerbers and drills |
| `bom.csv` | Assembly BOM (LCSC part numbers) |
| `positions.csv` | Pick-and-place (CPL) |
| `designators.csv`, `netlist.ipc` | Reference / electrical test |

C19/C20 (DNP) and TP1–TP9 are excluded from the BOM and CPL.

## Order checklist

1. **Stackup:** select **JLC04161H-7628**. The USB impedance depends on it.
2. **Edge rails:** J1–J7 and the module sit on the board outline. Four fiducials are on the
   board.
3. **Through-hole parts:** J1, J3–J6 and SW1–SW3. Add JLC's THT assembly, or drop them from
   the BOM and hand-solder them.
4. **Thermal pad:** U1's pad has 12 open 0.3 mm holes. Expect some solder wicking; via-in-pad
   filling avoids it at extra cost.
5. **Preview:** check part rotations in the placement preview before paying.
6. Several parts (including the module and terminals) are Extended types, each with a small
   setup fee.

## Rotation and position offsets

KiCad and JLC disagree on 0° for some packages. The corrections live in the schematic as
`FT Rotation Offset` / `FT Position Offset` fields, so they survive re-export. Keep
**AUTO TRANSLATE off** in the toolkit.

| Footprint | Rotation | Parts |
|---|---|---|
| `SOT-23` | 180° | Q2, Q4 |
| `SOT-89-3` | 180° | U3 |
| `TSOT-23-6` | 90° | U2 |
| `SOT-23-6` | 90° | U4 |
| `TSSOP-20` | 270° | U5 |
| `R_Array_Convex_4x0603` | 90° | RN1–RN3 |
| `Diodes_PowerDI3333-8` | 270° | Q1, Q3 |

| Part | Position offset (mm) |
|---|---|
| J2 (USB-C) | `0, 1.571` |
| U1 (module) | `0, -3.635` |
