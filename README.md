# ESP32-Based CAN-to-Wi-Fi Converter

A compact 2-layer CAN-to-Wi-Fi converter PCB built around an ESP32-WROOM-32 module and an SN65HVD230 CAN transceiver, designed in KiCad 10 from schematic capture to PCB layout.

The board is intended to interface with a vehicle's CAN bus through a 16-pin OBD-II connector and provide wireless access to CAN data using the ESP32. It incorporates a step-down power supply, USB-C programming interface, automatic boot and reset circuitry, CAN signal filtering, transient protection and status LEDs.

---
## Overview

This project covers the hardware development of a CAN-to-Wi-Fi interface, including schematic capture, component selection, footprint assignment, 2-layer PCB layout and the generation of PCB manufacturing files.

The schematic and component placement were developed with reference to a hardware design tutorial, while the PCB routing and design rule verification were carried out in KiCad 10.

The board integrates:

- ESP32-WROOM-32 microcontroller module with Wi-Fi and Bluetooth
- SN65HVD230 CAN transceiver
- 16-pin OBD-II male connector
- MP2338GTL-P synchronous buck converter
- USB-C interface with CH340C USB-to-UART bridge
- Automatic boot and reset circuit
- CAN common-mode choke and transient voltage protection
- Power and communication status LEDs
- Boot, reset and user push buttons
- 3-pin UART header
- 2-layer PCB with an antenna keep-out region

---
## Features

- CAN data acquisition and wireless communication hardware
- OBD-II interface for CAN_H, CAN_L, battery input and ground
- Onboard 3.3V power supply architecture with a 6.8µH inductor
- USB-C programming and serial debugging interface
- DTR/RTS-based automatic programming circuit
- USB ESD protection and CAN transient suppression
- 120Ω CAN termination resistor
- Dedicated Wi-Fi, Bluetooth, communication and fault indicator outputs
- Ground copper on both PCB layers
- Antenna keep-out region around the ESP32 module
- Zero ERC and DRC errors; fully routed PCB
- BOM and exported manufacturing files included

---
## Software Used

- **KiCad 10.0**

---
## Hardware Architecture

The schematic is organised into six functional blocks.

### Power Supply Block

The power supply is intended to accept a nominal 12 V battery input through the OBD-II connector or a 5 V supply through USB-C.

An **MP2338GTL-P synchronous buck converter** forms the 3.3 V supply architecture. The circuit includes a 6.8µH power inductor, input and output capacitors, feedback resistors, an enable network and soft-start circuitry. An SMAJ15CA TVS diode provides input transient suppression, while an SS34 Schottky diode is used in the USB power path.

Zero-ohm links connect the main 3.3 V rail to the ESP32 and CAN transceiver supply nets. The power supply connections and component values require further review before hardware operation.

### MCU Block

The **ESP32-WROOM-32** is the main processing and wireless communication module. Its integrated CAN-compatible TWAI controller is intended to communicate with the external CAN transceiver through GPIO4 (CAN_RX) and GPIO5 (CAN_TX).

The module is supported by four 100 nF decoupling capacitors, a reset button on EN, a boot button on GPIO0 and a three-pin UART header.

Wi-Fi data transfer and CAN message processing would be implemented through firmware in a subsequent development stage.

### Programmer/Debugger Block

The USB-C receptacle connects to a **CH340C USB-to-UART bridge**, providing a serial interface for programming and debugging the ESP32.

Two 5.1kΩ pull-down resistors are connected to the USB-C configuration channel pins. A USBLC6-4SC6 device provides ESD protection for the USB data lines.

Two SS8050 NPN transistors, controlled by the CH340C's DTR and RTS signals, implement the automatic boot and reset arrangement.

### CAN Block

An **SN65HVD230** transceiver converts the ESP32's single-ended CAN transmit and receive signals into differential CAN_H and CAN_L signals.

The CAN interface includes:

- ACT45B-510-2P-TL003 common-mode choke for common-mode noise suppression
- SZNUP2105L transient protection diode array
- 120Ω termination resistor (R14)
- 2.4kΩ slope-control resistor (R13)
- 100 nF supply decoupling capacitor

The termination configuration must be checked against the connected CAN network before use; an already-terminated vehicle bus may not require additional termination.

### OBD Connector

A **C-OBD-II-16M** male connector provides the interface to the external vehicle diagnostic port. Battery power and the differential CAN signals are routed from this connector to their corresponding circuit blocks.

### Status LEDs

Five GPIO-controlled LEDs provide dedicated outputs for communication, Wi-Fi, Bluetooth, fault and an additional status indication. Each LED has a 1kΩ current-limiting resistor.

A separate power LED indicates the intended 3.3 V supply status, and a user button is connected to GPIO2.

### Connector Pins

| Connector | Pin(s) | Function |
|---|---|---|
| J1 — USB-C | VBUS, D+, D−, CC1, CC2, GND | Power input, programming and serial communication |
| J2 — OBD-II | 5 | Ground (EXT_GND) |
| J2 — OBD-II | 6 | CAN_H |
| J2 — OBD-II | 14 | CAN_L |
| J2 — OBD-II | 16 | Battery input (V_BATT) |
| J3 — UART | 1, 2, 3 | TXD, RXD, GND |

Other OBD-II pins are not connected in this schematic.

---
## Schematic

The schematic was created in KiCad 10 and organised into separate blocks for power supply, MCU, programmer/debugger, status LEDs, CAN interface and OBD-II connector.

[View complete schematic (PDF)](docs/can_wifi_sch.pdf)

---
## PCB Design

The PCB uses a **2-layer stackup** with ground copper zones on both layers.

The ESP32 module is positioned along the top edge, with an antenna cut-out and keep-out region. The USB-C receptacle and programming circuitry are located near the side of the board, while the CAN interface, power supply and OBD-II connector occupy the lower section.

### PCB Stackup

| Physical Layer | KiCad Layer | Description |
|---|---|---|
| Layer 1 | F.Cu | Top copper |
| Layer 2 | B.Cu | Bottom copper |

### Layout Considerations

- Compact board outline with side cut-outs
- ESP32 antenna keep-out and board-edge placement
- Functional grouping of power, CAN and USB circuitry
- Placement of CAN filtering and protection components near the OBD-II interface
- Two-layer signal routing and ground copper distribution
- Supply decoupling near the associated ICs
- Accessible USB-C, OBD-II and UART connectors
- Through-via drill-size correction and connectivity verification

---
## 3D Views

### Front View

![Front 3D view](docs/can_wifi_3d1.png)

### Back View

![Back 3D view](docs/can_wifi_3d2.png)

---
## Copper Layer Layout

### Front Copper — F.Cu

![Front copper layout](docs/can_wifi_fcu.png)

### Back Copper — B.Cu

![Back copper layout](docs/can_wifi_bcu.png)

---
## PCB Specifications

| Parameter | Value |
|---|---|
| PCB layers | 2 |
| Board size | Approx. 47.55 × 68.97 mm (PCB only) |
| PCB thickness | 1.6 mm nominal |
| Copper thickness | 35 µm per layer |
| Design tool | KiCad 10.0.8 |
| Microcontroller | ESP32-WROOM-32 |
| Wireless connectivity | Wi-Fi / Bluetooth |
| CAN transceiver | SN65HVD230 |
| CAN connector | 16-pin OBD-II male |
| Input power | Nominal 12 V battery / 5 V USB |
| Intended logic supply | 3.3 V |
| Voltage regulator | MP2338GTL-P synchronous buck converter |
| USB-to-UART bridge | CH340C |
| Pads | 264 |
| Track segments | 598 |
| Vias | 75 |
| Nets | 94 |

Electrical specifications describe the intended design, not measured operating performance.

---
## Main Components

| Component | Part Number / Value |
|---|---|
| MCU and wireless module | ESP32-WROOM-32 |
| CAN transceiver | SN65HVD230 |
| USB-to-UART bridge | CH340C |
| Buck converter | MP2338GTL-P |
| CAN common-mode choke | ACT45B-510-2P-TL003 |
| CAN protection diode | SZNUP2105L |
| USB ESD protection | USBLC6-4SC6 |
| Input TVS diode | SMAJ15CA |
| Schottky diode | SS34 |
| Auto-programming transistors | 2 × SS8050 |
| Power inductor | 6.8 µH |
| CAN termination resistor | 120 Ω |
| OBD-II connector | C-OBD-II-16M |

---
## Design Verification

The saved schematic and PCB were checked using KiCad's Electrical Rules Checker (ERC) and Design Rules Checker (DRC).

| Verification | Result |
|---|---|
| ERC errors | 0 |
| DRC errors | 0 |
| Unconnected items | 0 |
| PCB routing | Completed |

The checks reported warnings relating to library availability and silkscreen/text geometry. These should be reviewed with the project libraries installed.

Passing the enabled error checks does not establish electrical functionality, EMC performance or automotive suitability.

---
## Learning Outcomes

This project provided hands-on experience with:

- CAN bus communication, differential signalling and OBD-II hardware interfacing.
- ESP32-based hardware design, wireless module placement and antenna keep-out regions.
- USB-C programming, UART communication and automatic boot/reset circuitry.
- Buck converter architecture, power supply decoupling, signal filtering and transient protection.
- Compact 2-layer PCB routing, footprint selection, via sizing and ERC/DRC verification.
- Generation of BOM, Gerber, drill and component position files in KiCad.

---
## Project Status

Schematic capture, PCB placement and routing, 3D visualisation and design rule checks have been completed. This repository documents an educational hardware design exercise; firmware development, fabrication and physical testing have not been performed.

The power supply requires further schematic review, including the buck converter output connection, bootstrap capacitor value and enable-net arrangement. CAN termination, input protection and automotive transient/EMC requirements also need verification before connecting the board to a vehicle.

Manufacturing outputs are included for documentation and are not presented as fabrication-ready files.

---
## Credits

Schematic and component placement reference: [CAN-to-Wi-Fi converter hardware design tutorial](https://www.youtube.com/watch?v=knJfXeaAado). Schematic implementation, footprint assignment, PCB routing and documentation were carried out in KiCad.

---
## License

Original contributions are released under the MIT License — see [LICENSE](LICENSE) for details. Third-party reference designs and library assets remain subject to their respective licensing terms.

---
## Author

**Srushti D Hebbar** — [GitHub](https://github.com/Srushti-D-Hebbar)
