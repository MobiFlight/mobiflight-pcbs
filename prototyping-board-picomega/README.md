# MobiFlight Prototyping Board – PicoMega

This is a variant of the [MobiFlight Prototyping Board](../prototyping-board/README.md) that uses the
[PicoMega](../picomega/README.md) (RP2354B) instead of the Arduino Mega 2560 Pro Mini.
The PicoMega is mounted on the back of the board, like the Mega.

The PicoMega has 48 GPIOs, but the Mega version uses 68 signals. To fit, some devices were removed.

## Changes compared to the Mega version

| Removed | Notes |
|---|---|
| Switch 6 – 10 | Switches 1 – 5 are still available |
| Stepper 2 | |
| Shift-Register 2 | |
| Servo 2 | |
| Pot 3 | Pot 1 and 2 are still available |
| Reset button | The PicoMega has its own reset button |

Other changes:
* **Button 6 and the push button of Encoder 4 share one pin (D10).**
* **Pot 1 and Pot 2 get 3.3V instead of 5V** (the ADC inputs accept up to 3.3V only).
* **3.3V logic levels.** The inputs are 5V tolerant, but the outputs drive 3.3V. The 7-Segment (MAX7219) and the
  Shift-Register get 3.3V signal levels. This is below the specified high level of a MAX7219 or 74HC595 powered with 5V.
  It often works, but it is not guaranteed. A 74HCT595 works reliably with 3.3V signals.
* The I2C connectors stay connected to 5V. The I2C lines are open drain and the pull-ups on the LCD modules pull to 5V,
  which the 5V tolerant inputs accept.

## Pin assignment

| Device | Signal | Mega 2560 | PicoMega |
|---|---|---|---|
| Button 1 – 5 | | D2 – D6 | D0 – D4 |
| Button 6 / Encoder 4 push button | | D26 / D12 | D10 |
| LED 1 – 5 | | D7 – D11 | D5 – D9 |
| LED 6 | | D13 | D11 |
| Switch 1 | 1 / 2 | D22 / D24 | D25 / D26 |
| Switch 2 | 1 / 2 | D14 / D15 | D12 / D13 |
| Switch 3 | 1 / 2 | D16 / D17 | D14 / D15 |
| Switch 4 | 1 / 2 | D18 / D19 | D16 / D17 |
| Switch 5 | 1 / 2 | D48 / D50 | D28 / D27 |
| 7-Segment 1 | DIN / CS / CLK | D23 / D25 / D27 | D22 / D23 / D24 |
| Encoder 1 | A / B / Push | D28 / D30 / D32 | D18 / D20 / D44 |
| Encoder 2 | A / B / Push | D29 / D31 / D33 | D19 / D21 / D43 |
| Encoder 3 | A / B / Push | D44 / D46 / A13 | D35 / D34 / D45 |
| Encoder 4 | A / B / Push | A14 / A15 / D12 | D47 / D46 / D10 |
| Pot 1 / Pot 2 | | A0 / A1 | D40 (A0) / D41 (A1) |
| Shift-Register 1 | Latch / Clock / Data | D45 / D47 / D49 | D31 / D30 / D29 |
| Servo 1 | | D35 | D42 |
| Stepper 1 | Pin 1 – 4 | D36 / D38 / D40 / D42 | D39 / D38 / D37 / D36 |
| LCD 1 + 2 | SDA / SCL | D20 / D21 | D32 / D33 (I2C0) |

All 48 GPIOs are in use. The LEDs and the servo each have their own PWM channel.

## Status

* Schematic: done and checked against the Mega version (netlist compare, ERC).
* PCB: still contains the Mega 2560 layout. Next steps in KiCad:
  1. *Tools → Update PCB from Schematic* (with "Delete footprints with no symbols" enabled).
  2. Place U1 (PicoMega) on the back side at the position of the old Mega. The row spacing is the same as on the Mega (35.56 mm).
  3. Check the pin 1 orientation of the PicoMega against the module.
  4. Delete the old tracks around U1 and route again.
  5. Remove the outlines and silkscreen of the removed connectors and update the silkscreen texts.
* A MobiFlight configuration (`.mfmc`) for this board is still missing.
