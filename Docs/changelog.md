# Changelog

## Rev B (30 December 2026)

| Change | Rev A | Rev B | Reason |
|---|---|---|---|
| U1 footprint | MSOP-8 | TSOT-23-5 | The LT8300 comes in TSOT-23-5, so Rev A could not be assembled |
| U1 VIN and R1 | Connected to the snubber node | Connected to `IN` | The controller must be powered from the input |
| T1 | 750318525 | 750312557 | Suits this design's turns ratio and inductance |
| R3 | 1 MΩ | 316 kΩ | Sets the output to 5 V |
| R2 | 40.2 kΩ | 182 kΩ | Allows a 12 V input |
| Snubber | Resistor and capacitor with a 1N4148 | 68 V zener with a BAV21W | The 1N4148's 100 V rating was too low |
| C1 | 47 µF, no voltage given | 4.7 µF, 100 V | Rated for a 50 V input |
| C2 | 47 nF, no voltage given | 100 nF, 100 V | Decoupling at U1 |
| Load resistor | 16 Ω | 3.3 kΩ | Now only a minimum load |
| Layout | | Re-placed and rerouted | Smaller board, 8 mm isolation target, separate ground pours |

## Rev A

First version. Not suitable for manufacture.
