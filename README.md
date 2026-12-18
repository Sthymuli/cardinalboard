# Cardinalboard
smaller board that goes with [the motherboard](https://github.com/Sthymuli/motherboard)

## 3D view

| Top | Bottom |
|---|---|
| ![Top side 3D render](exports/Sthymuli-cardinalboard_3d_top.png) | ![Bottom side 3D render](exports/Sthymuli-cardinalboard_3d_bottom.png) |

## Cost estimate (JLCPCB, 2026-12-16)

One robot set needs 4 cardinal boards (one per side) plus 1 [motherboard](https://github.com/Sthymuli/motherboard#cost-estimate-jlcpcb-2026-12-13). Order totals in USD for the cardinal boards only, before shipping, VAT and duties.

| Robot sets | 1 | 3 | 5 | 10 | 20 | 50 | 100 | 1000 |
|---|---|---|---|---|---|---|---|---|
| **Cardinal boards** (count) | 4 | 12 | 20 | 40 | 80 | 200 | 400 | 4000 |
| PCB, 2 layers (estimate) | 7 | 10 | 13 | 22 | 38 | 75 | 130 | 950 |
| Parts | 42 | 109 | 179 | 313 | 622 | 1 383 | 2 765 | 26 833 |
| Assembly | 82 | 87 | 91 | 101 | 121 | 183 | 285 | 2 132 |
| **Total** | **131** | **205** | **283** | **436** | **781** | **1 640** | **3 180** | **29 914** |
| **Per robot** (4 boards) | 131 | 68 | 57 | 44 | 39 | 33 | 32 | 29.9 |
| One cardinal board | 32.7 | 17.1 | 14.1 | 10.9 | 9.8 | 8.2 | 8.0 | 7.5 |

How the figures were made:

* **Parts:** the [BOM export](exports/Sthymuli-cardinalboard_bom.csv) (VL53L5CX sensor stub only, APDS-9960 side not fitted), with live JLC part-page prices on 2026-12-16 at the price break for the order quantity, plus about 2 % attrition on passives and LEDs. Basic passives (100 nF, 4.7 µF, 10 µF, 47k, 1k, red LED) use typical JLC basic-part prices; together they are under $0.05 per board.
* **Assembly:** Standard PCBA, because the board has parts on both sides (36 top, 4 bottom) plus a through-hole part. Same fees as the motherboard estimate, from the [JLC PCBA price page](https://jlcpcb.com/help/article/pcb-assembly-price):
  * Setup, double-sided: $51.12.
  * Stencil: $16.42.
  * SMT: $0.0016 per joint, with a minimum of $0.48 per board. 150 SMT joints per board, so every board pays the minimum.
  * Hand soldering: $0.0164 per joint plus $3.58 per order. 2 through-hole joints per board (18650 holder).
  * Feeder loading: $1.53 per unique extended part (6 SMT extended parts).
* **PCB:** an estimate, not a live quote. 2 layers, 140.1 × 45.1 mm panel including the sensor stub. Check on the JLC quote page.
* **Not included:** shipping, VAT, duties, X-ray (the LSM6DS3TR-C is flagged "X-ray required" by JLC) and fixture fees, the 18650 cell, the FFC cable, enclosure.

Main cost drivers:

* **VL53L5CX:** $4.8–7.2 per board, about 70 % of the parts cost at volume and the largest single cost in the robot.
* **LSM6DS3TR-C:** $0.8–1.3 per board. The 12 WS2812B-V6 LEDs add about $0.6–1.0.
* **Small runs:** about $80 of fixed fees per order (setup, stencil, feeder loading and the hand-soldering order fee), which is most of the cost below 10 sets.
* **SMT minimum:** each board pays $0.48 instead of $0.24 for its joints. Panelising 2 boards per panel would save about $960 at 1000 sets.

Stock at JLC on 2026-12-16:

* **X6511WRS-05H (C5242198), the J3 header:** 403 orderable, just enough for 100 sets and short above that.
* **VL53L5CX (C3178303):** 1 914 orderable, short from about 480 sets.
* **18650 holder (C5290175):** 1 197 orderable, short from about 300 sets (this and the VL53L5CX are short at 1000 sets).
* **FPC connector (C262721):** 3 570 orderable, short from about 890 sets.

## Exports

Regenerated automatically by the [export workflow](.github/workflows/export.yml) on every push to `main` that changes the design:

* [Schematic (PDF)](exports/Sthymuli-cardinalboard_schematic.pdf)
* [Layout (PDF, one page per layer)](exports/Sthymuli-cardinalboard_layout.pdf)
* 3D models (STEP), one per board as they are after breaking the mouse-bite tabs, for fit checks in the enclosure CAD:
  * [main board](exports/Sthymuli-cardinalboard.step)
  * [sensor board](exports/Sthymuli-cardinalboard_sensor.step) (mounts at 90° on J2)
* [3D render, top](exports/Sthymuli-cardinalboard_3d_top.png) / [bottom](exports/Sthymuli-cardinalboard_3d_bottom.png)
* JLCPCB fabrication files for the whole panel (main board + sensor stub):
  * [Gerbers + drill (zip)](exports/Sthymuli-cardinalboard_gerbers.zip)
  * [BOM (CSV)](exports/Sthymuli-cardinalboard_bom.csv)
  * [Placement / CPL (CSV)](exports/Sthymuli-cardinalboard_cpl.csv); bottom-side rotations are converted to JLC's convention (180 - KiCad angle), because KiCad mirrors bottom parts and JLC does not

To run the same export locally: `scripts/export.sh` (see the comment at the top of the script for the Flatpak KiCad variant).
