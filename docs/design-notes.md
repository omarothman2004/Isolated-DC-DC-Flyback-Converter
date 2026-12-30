# Design notes

All values here are calculated from the component values in the schematic. None has been measured yet.

## Output voltage

The LT8300 sets the output from the turns ratio and R3:

`R3 = N × (VOUT + VF) / 100 µA`

With N = 6 and R3 = 316 kΩ, VOUT + VF = 5.27 V. That gives 5 V out with a D1 forward drop of about 0.27 V. The real drop changes with current and temperature, so expect a small error in the output.

## Input turn-on and turn-off (R1, R2)

| Threshold | Formula | Result |
|---|---|---|
| Turn-on | `1.239 × (R1 + R2) / R2 + 2.5 µA × R1` | 10.5 V |
| Turn-off | `1.223 × (R1 + R2) / R2` | 7.9 V |

R1 = 1 MΩ and R2 = 182 kΩ. The formulas are from the LT8300 datasheet. The thresholds allow operation from a 12 V supply with margin.

## Voltage stress at 50 V input

| Item | Calculation | Stress | Rating |
|---|---|---|---|
| LT8300 switch (SW) | 50 V + 68 V zener + diode drop | about 120 V | 150 V |
| D1 reverse voltage | 50 / 6 + 5 V | about 13.3 V | 100 V |

These exclude any ringing above the clamp. DZ1's tolerance also moves the first figure.

## Component choices

| Part | Value | Purpose |
|---|---|---|
| U1 | LT8300 | Controller with built-in 150 V switch |
| T1 | 750312557 | 6:1 transformer. Its 300 µH is above the 214 µH minimum calculated for this design |
| D1 | MBRS1100 | Output rectifier |
| DZ1 | BZT52-B68J, 68 V | Clamps the leakage spike |
| DSNUB1 | BAV21W, 200 V | Lets the clamp conduct only during the spike |
| C1 | 4.7 µF, 100 V | Input energy storage |
| C2 | 100 nF, 100 V | High-frequency decoupling at the VIN pin |
| C3, C4 | 47 µF, 16 V each | Output capacitors |
| R1, R2 | 1 MΩ, 182 kΩ | Set the turn-on voltage |
| R3 | 316 kΩ | Sets the output voltage |
| RLOAD1 | 3.3 kΩ | Minimum load, about 1.5 mA, to stop the output drifting up with nothing connected |

## Nets and net classes

| Class | Nets | Clearance | Track |
|---|---|---|---|
| `PRI_SW` | `SW`, `CLAMP` | 0.6 mm | 0.8 mm |
| `PRI_PWR` | `IN`, `PRI_GND` | 0.3 mm | 0.8 mm |
| `PRI_SENSE` | `EN`, `RFB` | 0.2 mm | 0.25 mm |
| `SEC_PWR` | `VOUT+`, `SEC_GND`, `SEC_SW` | 0.3 mm | 1.2 mm |

## Layout rules

- Keep 8 mm between primary and secondary copper on both layers.
- Keep the `SW` area small, because it switches quickly and radiates noise.
- Place C2 beside U1.
- Use separate ground pours for `PRI_GND` and `SEC_GND`, on the bottom layer only.
