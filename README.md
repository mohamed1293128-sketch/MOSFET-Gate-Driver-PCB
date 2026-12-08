# MOSFET Gate Driver PCB

A custom two-layer MOSFET gate-driver PCB built around the **IRFZ44N N-channel MOSFET** and **TLP250 optocoupler gate driver**. The board is intended for switching DC loads from a 12 V supply, such as brushed DC motors, using an external PWM control signal.

> **Status:** Fabricated and tested. The PCB operates, but load current, thermal performance, and safe operating limits depend on the MOSFET, cooling, PCB assembly, power supply, and connected load.

## Features

- IRFZ44N N-channel power MOSFET
- TLP250 optocoupler gate driver for control-side isolation
- Designed for a 12 V DC power system
- PWM-compatible MOSFET switching
- Two-layer PCB
- Fabrication-compatible with **non-plated through holes (NPTH) only**

## PCB Fabrication Constraints

The PCB was designed around the following manufacturer constraints:

| Parameter | Design constraint |
|---|---:|
| PCB layers | 2 |
| Through-hole plating | No PTH |
| Minimum track width | 0.4 mm |
| Minimum clearance | 0.4 mm |
| Via diameter | 1.4 mm |
| Via drill diameter | 0.6 mm |

**Optocoupler assembly exception:** Optocoupler pin 8 must be soldered from both the top and bottom sides as required by this board's assembly. Inspect this joint carefully after soldering.

Because the fabrication process does not provide plated through holes, do not assume that ordinary vias or through-hole component pads are electrically connected between copper layers. Provide the required soldered connections manually during assembly.

## Design Images

### Schematic

![MOSFET gate driver schematic](Sch.png)

### PCB Layout

![PCB layout](Layout.jpeg)

### 3D PCB Render

![3D render of the MOSFET gate driver PCB](3D.png)

## Components and Bill of Materials

The component values below are transcribed from the project schematic. Package information is included where supplied; see [BOM.csv](BOM.csv) for the full reference-designator list.

| Ref. | Component | Value / Part | Package / Size |
|---|---|---|---|
| Q1 | N-channel MOSFET | IRFZ44N | TO-220 |
| U1 | Optocoupler gate driver | TLP250 | DIP-8 |
| D1 | Signal diode | 1N4148W | SMD; exact footprint to verify |
| D2, D4 | Indicator LEDs | LED; color/part number not specified | SMD; footprint to verify |
| D3 | TVS protection diode | TVS; exact part number not specified | SMD; footprint to verify |
| D5 | Zener diode | MM1Z15 | SMD; exact footprint to verify |
| D6 | Schottky diode | SS56 | SMD; exact footprint to verify |
| R1 | Resistor | 390 Ω | 0805 SMD |
| R2 | Resistor | 22 Ω | 0805 SMD |
| R3 | Resistor | 10 kΩ | 0805 SMD |
| R4 | Resistor | 1 kΩ | 0805 SMD |
| R5 | Resistor | 2.2 kΩ | 0805 SMD |
| C1 | Decoupling capacitor | 100 nF | 0805 SMD |
| C2 | Polarized capacitor | 10 µF | Approx. 12 × 12.5 mm; confirm exact footprint |

**BOM notes:**
- The 0805 package designation is recorded for R1–R5 and C1.
- C2 is believed to be approximately 12 × 12.5 mm; verify its exact footprint and lead spacing against the physical part or KiCad footprint before ordering.
- D3 is labelled only as a TVS in the schematic; its exact voltage, package, and manufacturer part number are not specified.
- D2 and D4 are shown as LEDs; their colors and exact part numbers are not specified.
- Diode package details and connector pitches should be verified against the KiCad project and physical PCB before ordering parts.

## Operating Notes and Safety

- Verify the supply polarity and all connections before applying power.
- Use a suitable gate-driver supply and observe the TLP250 and MOSFET datasheet limits.
- The IRFZ44N is not a logic-level MOSFET. Confirm that the gate voltage is sufficient for the intended load current.
- Use an appropriately rated power supply, wiring, connectors, and fuse.
- Check MOSFET temperature under the actual load. Add a heatsink when required.
- A motor that becomes unusually hot, smells, or draws excessive current must be disconnected and investigated. A series resistor is not a general solution for motor overheating.
- Start testing with a current-limited supply and a low PWM duty cycle.
- This project is provided for educational use. The builder is responsible for validating electrical and thermal limits before operating a load.

## Repository Contents

- Schematic and PCB design images
- Gerber fabrication archive
- [Bill of Materials](BOM.csv)
- [MIT License](LICENSE)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
