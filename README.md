# Isolated Flyback DC-DC Converter (LT8300)

A 2-layer, isolated DC-DC converter that turns a 12–50 V input into 5 V. The output is electrically separate from the input: energy crosses through a transformer, and the LT8300 regulates the output from the primary side, so no optocoupler is needed.

**Status:** final checks before manufacture. Not yet built or tested, so the performance figures below are calculated, not measured.

> **Known issue:** in the current PCB file and gerbers, the `PRI_GND` text is beside the `IN` screw on J1. Connecting an input by that label would reverse the supply. Follow the [Connections](#connections) table. **Do not order from the gerbers in this repository until the label is corrected.**

See the [schematic PDF](Design%20Files/flybackconverter_rev2.pdf).

## Specification

| Parameter | Value |
|---|---|
| Input voltage | 12–50 V DC |
| Turn-on / turn-off voltage | 10.5 V rising / 7.9 V falling |
| Output voltage | 5 V DC |
| Output current (estimated maximum) | 0.19 A at 12 V in, 0.30 A at 24 V in, 0.34 A at 30 V in |
| Controller | Analog Devices LT8300, TSOT-23-5 |
| Transformer | Würth 750312557, 6:1, 300 µH |
| Primary-to-secondary spacing | 8 mm design target |
| Board | 2 layers, about 65.4 × 25.6 mm, 1.6 mm FR-4, 1 oz copper |

> **Safety:** the isolation barrier has not been tested or certified. Do not use this board for mains input, or anywhere people rely on the isolation for protection.

## How it works

1. **Switch on:** the LT8300 connects the transformer primary across the input, and energy builds up in the core.
2. **Switch off:** that energy transfers to the secondary, through D1, into the output capacitors.
3. **Regulation:** while D1 conducts, the output voltage is reflected back to the primary. The LT8300 reads it through R3.
4. **Clamping:** DZ1 and DSNUB1 limit the voltage spike caused by leakage inductance, protecting the 150 V switch inside the LT8300.

The two grounds, `PRI_GND` and `SEC_GND`, are never connected on the board.

## Connections

| Connector | Screw | Net |
|---|---|---|
| J1 (input) | Top | `PRI_GND` |
| J1 (input) | Bottom | `IN`, 12–50 V |
| J2 (output) | Top | `VOUT+`, +5 V |
| J2 (output) | Bottom | `SEC_GND` |

Check polarity with a multimeter before connecting a load.

Test points: TP1 `IN`, TP2 `PRI_GND`, TP4 `VOUT+`, TP5 `SEC_GND`. There is no TP3.

## Documentation

- [Design notes](Docs/design-notes.md): calculations, component choices and layout rules
- [Test plan](Docs/test-plan.md): first power-up using a bench supply and multimeter
- [Manufacturing](Docs/manufacturing.md): JLCPCB settings, parts and checks
- [Changelog](Docs/changelog.md): what changed from Rev A and why

## Repository structure

| Folder | Contents |
|---|---|
| `Design Files/` | KiCad project, schematic and PCB, schematic PDFs, netlist, BOM and autorouter files |
| `Design Files/production/` | Gerbers, placement file, netlist and BOMs. Use `LT8300_Flyback_JLCPCB_BOM.csv` for assembly, because it has the part numbers |
| `Design Files/LT8300_Flyback_RevA-backups/` | KiCad backups of Rev A, kept for reference only. Do not manufacture from them |
| `Docs/` | Design documentation and DRC reports |
| `Silkscreen/` | Logo used on the board |
| `Plugins/` | KiCad plugins used, by their own authors |
| `CAD/`, `3D Renders/` | Empty for now |

## Tools

Designed in KiCad 10. Open `Design Files/LT8300 Flyback Converter.kicad_pro`. See [LICENSE](LICENSE) for terms of use.
