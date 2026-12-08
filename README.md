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

## Main Components

| Component | Function |
|---|---|
| IRFZ44N | N-channel power MOSFET |
| TLP250 | Optically isolated MOSFET gate driver |
| Gate resistors | Control gate charging and discharging |
| Gate protection components | Help protect the MOSFET gate |
| Power and decoupling capacitors | Support the driver supply |

Refer to the schematic and BOM in the repository for the complete component values and part numbers.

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

The repository contains the project design files. Add the following as they become available:

- KiCad schematic and PCB source files
- Gerber and drill files used for fabrication
- Bill of Materials (BOM)
- PCB renders and photographs of the assembled board
- Test setup and measured results

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
