# Manufacturing

## PCB settings (JLCPCB)

| Setting | Value |
|---|---|
| Material and layers | FR-4, 2 layers |
| Thickness | 1.6 mm |
| Copper | 1 oz |
| Surface finish | Lead-free HASL |
| Solder mask | Green |
| Quantity | 5 |
| Assembly | Economic, top side only |

## Parts

[`LT8300_Flyback_JLCPCB_BOM.csv`](../Design%20Files/production/LT8300_Flyback_JLCPCB_BOM.csv) lists every part with its JLCPCB number. TP1, TP2, TP4 and TP5 are bare pads, so they are left out.

**T1 (C17294852) was out of stock at JLCPCB on 30 December 2026.** Either pre-order it there, or buy it from a distributor and solder it by hand.

## Checks before ordering

- [ ] J1's labels match its screws: `PRI_GND` at the top, `IN` at the bottom
- [ ] DRC passes with no errors and no unconnected items
- [ ] Gerbers and drill files come from the same export
- [ ] The preview shows 2 layers and about 65.4 × 25.6 mm
- [ ] U1 pin 1 matches the board marking in the placement preview
- [ ] The stripes on D1, DZ1 and DSNUB1 match the board markings
- [ ] Every BOM line is in stock, apart from T1 if hand-soldering
