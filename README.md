# Auto-Clamp Dual Flying-Probe PCB Tester: PCB and Schematic

Wiring schematic of the prototype and the KiCad boards used as the board under test.
Team **Voltforge4**, Hardware Hackathon 4.0.

Other repositories: [Code](https://github.com/SriSanjai01/Hardware_Hackathon4.0_Code) · [CAD](https://github.com/SriSanjai01/Hardware_Hackathon4.0_CAD) · [Main project, photos, video and documentation](https://github.com/SriSanjai01/Hardware_Hackathon4.0_Automated_PCB_Tester)

## Schematic

![Schematic of the prototype wiring](Schematic/prototype_wiring.svg)

Files: [KiCad project](Schematic) · [PDF](Schematic/prototype_wiring.pdf)

The prototype is wired on a breadboard. This schematic records that wiring. **A controller PCB has not been designed yet.**

| ESP32-C6 pin | Net | Connected to |
|---|---|---|
| GPIO1 | ARM_L_TOP | MG995, left arm, top |
| GPIO3 | ARM_L_BOTTOM | MG995, left arm, bottom |
| GPIO0 | ARM_R_TOP | MG995, right arm, top |
| GPIO2 | ARM_R_BOTTOM | MG995, right arm, bottom |
| GPIO18 | PROBE_L_LIFT | MG90S, left probe lift |
| GPIO19 | PROBE_R_LIFT | MG90S, right probe lift |
| GPIO20 | CLAMP_L | MG90S, left clamp |
| GPIO21 | CLAMP_R | MG90S, right clamp |
| GPIO6 | PROBE_DRIVE | Left probe pin |
| GPIO7 | PROBE_READ | Right probe pin |
| GND | GND | Ground of the 5 V servo supply |

- All eight servos use a separate 5 V supply. Do not power them from the ESP32-C6.
- The ground of the 5 V supply and the ground of the ESP32-C6 must be joined.

## Boards under test

These are small boards for the tester to check. They are not the controller board.

| 35 × 35 mm demo board | 40 × 40 mm test board |
|---|---|
| ![35 x 35 mm demo board](Test_Boards/demo_3_pads_35x35.svg) | ![40 x 40 mm test board](Test_Boards/test_board_40x40.svg) |
| [`demo_3_pads_35x35.kicad_pcb`](Test_Boards/demo_3_pads_35x35.kicad_pcb) | [`test_board_40x40.kicad_pcb`](Test_Boards/test_board_40x40.kicad_pcb) |
| 3 pads. TP1 and TP2 should be connected; TP3 is separate | 8 pads on 4 nets: GND, VCC, SIG1 and SIG2 |

The files hold the outline, pads and nets that the dashboard needs. **The copper tracks between the pads are not drawn yet**, so add them before ordering these boards.

## How to open

1. Install [KiCad](https://www.kicad.org/) 9 or newer. The files were checked in KiCad 10.
2. Schematic: open `Schematic/prototype_wiring.kicad_pro`.
3. Boards: open a `.kicad_pcb` file from `Test_Boards` in the KiCad PCB Editor.
4. To use a board with the tester, drop its `.kicad_pcb` file on the [dashboard](https://srisanjai01.github.io/Hardware_Hackathon4.0_Automated_PCB_Tester/dashboard/).
