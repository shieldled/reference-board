# Firmware notes

Things firmware must do (or avoid) on this hardware. Pin assignments are in the
[GPIO map](../README.md#gpio-map).

## Flashing and recovery

- **Normal flashing** is over USB-C: `idf.py -p /dev/ttyACM0 flash monitor`. The
  USB-Serial-JTAG puts the chip into download mode automatically.
- **If USB stops responding** (firmware took over IO19/IO20, disabled USB-Serial-JTAG, or
  crashes early): hold **BOOT**, press **RESET**. Unplugging USB does not reset the board
  while J1 is powered.
- **UART fallback:** J8 carries UART0 at 3.3 V, 115200 baud. The ROM boot log appears there,
  and you can flash through it.

### eFuses

| Fuse | Action | Why |
|---|---|---|
| `DIS_USB_OTG_DOWNLOAD_MODE` | **Burn** on production boards | USB-OTG download mode drives SD CLK high while the card is unpowered, back-powering it. USB-Serial-JTAG flashing is unaffected. |
| `STRAP_JTAG_SEL` | Never burn | IO3 floats and would then select the JTAG source. |
| VDD_SPI / flash voltage | Never burn | The N16R8 runs flash and PSRAM at 3.3 V (IO45's internal pull-down selects it). |

### sdkconfig

- `CONFIG_SPIRAM_MODE_OCT` (octal PSRAM on IO35–IO37).

## LED outputs

- Drive IO9–IO12 with RMT / `led_strip`. U5 buffers them to 5 V, non-inverting.
- **IO13 is the output enable, active low.** The outputs are off from reset (R19 pull-up).
  - Enable only while VIN is present, and disable as soon as it drops.
  - On USB-only power U5 is still powered but the strips are not. Driving their data inputs
    back-powers them through their input clamps.
- **Signal level:** the outputs reach a full 5 V only with **≥ 5.5 V** at J1. At 5 V in, or on
  USB only, they sit around 4.5 V, which still clears the WS2812B's ~3.5 V input-high threshold.

## VIN and VBUS sensing

| Signal | Pin | Divider | Reading |
|---|---|---|---|
| VIN | IO6 (ADC1 ch 5) | 100k / 10k | V(IO6) = VIN / 11 (12 V → 1.09 V) |
| VBUS | IO7 (digital) | 22k / 33k | 3.0 V when VBUS = 5 V |

- **VIN:** use `ADC_ATTEN_DB_12` (`ADC_ATTEN_DB_11` before ESP-IDF 5.2) with calibration.
  Treat VIN as present above **4.3 V** (0.39 V at the pin). D1 leakage can lift an unloaded VIN
  to a few volts on USB power. ~1 ms filter lag; unaffected by Wi-Fi.
- **VBUS:** the board is self-powered, so a USB device stack must monitor VBUS. With TinyUSB,
  set `self_powered = true` and `vbus_monitor_io = 7`, and attach only while IO7 is high.

## microSD

```c
slot.width = 4;
slot.clk = 40; slot.cmd = 41;
slot.d0 = 39; slot.d1 = 38; slot.d2 = 2; slot.d3 = 42;
slot.cd = 1;   slot.wp = GPIO_NUM_NC;
```

- External 10k pull-ups on CMD and D0–D3; the internal pull-up flag isn't needed.
- Start at 20 MHz (`SDMMC_FREQ_DEFAULT`); validate 40 MHz on your board.
- **Card detect (IO1):** expected active low (low = inserted). The socket drawing doesn't
  document the switch, so confirm the polarity on the first board. Debounce ~50–100 ms.

### Card power sequencing (IO14, active low)

1. **At boot:** keep IO14 high for **≥ 250 ms** so the card fully resets.
2. **Power up:** card detected → IO14 low → wait **≥ 20 ms** → init host → mount.
3. **Power down:** unmount → deinit host → set CLK/CMD/D0–D3 to inputs, no pull → IO14 high.
   Wait ≥ 250 ms before powering up again.

> Never drive the SD pins while the card supply is off: it back-powers the card.

## Buttons, LED, USB power budget

- BOOT (IO0) and the user button (IO4) are active low with 10k pull-ups and no RC: debounce in
  software. Holding IO0 during reset enters download mode.
- Status LED on IO5, active high (~1.4 mA).
- On USB-only power the 5.1k CC resistors request the default 500 mA. Keep Wi-Fi TX peaks plus
  the SD card within that.
