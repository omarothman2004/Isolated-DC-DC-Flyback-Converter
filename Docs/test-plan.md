# Test plan

For a single-channel bench supply (31 V maximum) and a multimeter. **No results have been recorded yet.**

Without an oscilloscope, this plan cannot check output ripple, the `SW` waveform or the size of the clamp spike. Testing above 31 V input is also not covered.

## 1. Before power

| Check | Expected | Result |
|---|---|---|
| Inspect solder joints and the direction of U1, D1, DZ1 and DSNUB1 | Matches the board markings | |
| Resistance, TP1 to TP2 (input) | Not a short | |
| Resistance, TP4 to TP5 (output) | Not a short; about 3.3 kΩ or lower once settled | |
| Resistance, TP2 to TP5 (`PRI_GND` to `SEC_GND`) | Open circuit | |

The last check shows the grounds are not connected. It does not prove the isolation voltage.

## 2. First power-up, no load

1. Set the supply to 0 V with a 50 mA current limit.
2. Connect it to J1, checking the polarity.
3. Raise the voltage slowly to 12 V, watching the current. Switch off at once if it reaches the limit and stays there below 10 V, or if anything gets hot.
4. If the output does not start at 12 V, raise the limit to 200 mA and try again.

| Check | Expected | Result |
|---|---|---|
| Input voltage when the output starts | About 10.5 V | |
| Output, TP4 to TP5, at 12 V in | About 5 V | |
| Input voltage when the output stops, turning down | About 7.9 V | |

## 3. Load test

Use resistors rated for at least twice the power shown. They will get hot. Set the current limit to 300 mA.

| Input | Load resistor | Load current | Load power | Output voltage |
|---|---|---|---|---|
| 12 V | 100 Ω | 50 mA | 0.25 W | |
| 12 V | 47 Ω | 106 mA | 0.53 W | |
| 24 V | 47 Ω | 106 mA | 0.53 W | |
| 24 V | 22 Ω | 227 mA | 1.14 W | |
| 30 V | 22 Ω | 227 mA | 1.14 W | |

For efficiency, also record the input current at each point:

`efficiency = (VOUT × IOUT) / (VIN × IIN)`

## Measuring safely

- Do not connect the multimeter between the two grounds in current mode, because that joins both sides.
- Do not probe `SW` or `CLAMP`. They can reach about 100 V even from a 31 V input.
