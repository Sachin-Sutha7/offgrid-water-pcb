# Off-Grid Water Monitor PCB

A 2-layer carrier board I designed in KiCad 10 to replace the breadboard wiring of my [Off-Grid Water Management System](https://github.com/Sachin-Sutha7/offgrid-water-system). The ESP32 dev board, relay module and buck converter plug into it, and the float switches and battery connect through screw terminals.

This is a design project: the board passes all of KiCad's design checks and the Gerber files are ready to manufacture, but it has not been ordered or built.

![3D render of the board](docs/board-3d-angle.png)

## Why I made it

The original system was wired on a breadboard with jumper wires, which works for a prototype but comes loose easily. I wanted to learn PCB design by turning a circuit I already understood into a proper board. Every pin matches the ESP32 sketch in the original project, so the same code would run on it without changes.

## What's on the board

| Part | Connects to | Notes |
|---|---|---|
| Two 1×19 female headers (J1, J2) | 38-pin ESP32 dev board | Socketed so the ESP32 can be removed. Rows placed 25.4 mm apart |
| Screw terminals J3 (UPPER), J4 (LOWER) | GPIO 18, GPIO 19, GND | Float switches. The code uses the ESP32's internal pull-ups, so no resistors are needed |
| 3-pin header J5 (IN, VCC, GND) | GPIO 23, 5 V, GND | Active-LOW relay module that switches the fill pump. Pump wiring stays on the relay, off this board |
| LEDs D1–D3 + 220 Ω resistors R1–R3 | 3.3 V → resistor → LED → GPIO 25 / 26 / 27 | Green / amber / red status LEDs, common-anode (LOW = on) |
| Screw terminal J6 (BATT 9V) | Battery + and − | Power input |
| F1, 1 A resettable fuse (Bourns MF-RHT100) | Battery + | Protects against shorts |
| D4, 1N5819 Schottky diode | After the fuse | Reverse-polarity protection |
| 4-pin header J7 (BUCK) | IN+, GND, 5 V, GND | Connects to the buck converter module that steps the battery down to 5 V |

## Design details

- 80 × 60 mm, 2 layers, all through-hole parts for hand soldering
- 0.4 mm signal traces; 1.0 mm traces for 5 V, GND and the battery path
- Ground fill on the back layer connects every GND pad
- Passes the Electrical Rules Check (schematic), the Design Rules Check (board) and the schematic/board parity check with 0 errors

![Top view](docs/board-3d-top.png)

## Files

- [`docs/schematic.pdf`](docs/schematic.pdf): the full schematic
- [`kicad/`](kicad/): KiCad 10 project, schematic and board files
- [`fabrication/offgrid-water-board-gerbers.zip`](fabrication/offgrid-water-board-gerbers.zip): Gerber and drill files

## What I learned

- Turning a working breadboard circuit into a schematic with net labels, and matching connector pins to a real dev board's pinout
- Choosing footprints that match real parts, and placing parts so the routing stays simple
- Fixing ERC and DRC errors, including a label mismatch caused by typing a zero instead of the letter O in "GPIO"

## Built with

KiCad 10 · ESP32 · 2-layer PCB design
