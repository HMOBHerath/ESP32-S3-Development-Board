# ESP32-S3 Custom Development Board

A custom **2-layer ESP32-S3 development board PCB** designed for embedded-system development and prototyping.

The PCB layout was developed using the **ESP32-S3-DevKitM-1 reference schematic** as a technical reference. This project was created to develop practical experience in PCB layout, component placement, routing, power distribution, USB interfacing, and embedded hardware design.

> **Status:** PCB design completed. Manufacturing and physical hardware validation are pending.

## PCB Layout

### Top Layer

![ESP32-S3 Top Layer](Images/ESP32_S3_Top_Layer.png)

### Bottom Layer

![ESP32-S3 Bottom Layer](Images/ESP32_S3_Bottom_Layer.png)

## Schematic

![ESP32-S3 Schematic](Images/ESP32_S3_Schematic.png)

## Main Features

- ESP32-S3-MINI-1 module
- 2-layer PCB design
- USB-to-UART interface
- Native ESP32-S3 USB interface
- 3.3 V regulated power supply
- Boot and reset controls
- RGB status LED
- GPIO breakout headers
- Power filtering and decoupling
- USB protection circuitry
- Ground-plane implementation

## Main Hardware

| Component | Function |
|---|---|
| ESP32-S3-MINI-1 | Main microcontroller module |
| CP2102N | USB-to-UART communication |
| SGM2212-3.3 | 3.3 V voltage regulator |
| SK68XXMINI-HS | RGB status LED |
| USB Connectors | Power, programming and communication |
| GPIO Headers | Peripheral and GPIO access |

## Design Work

The PCB development involved:

- Studying the ESP32-S3 reference design
- Component placement
- Footprint arrangement
- Signal routing
- Power routing
- USB interface routing
- GPIO breakout routing
- Ground-plane implementation
- Placement of decoupling and protection components

## Project Status

| Stage | Status |
|---|---|
| Schematic Reference Study | ✅ Complete |
| Component Placement | ✅ Complete |
| PCB Routing | ✅ Complete |
| Top/Bottom Layer Design | ✅ Complete |
| Manufacturing | ❌ Not yet manufactured |
| Assembly | ⏳ Pending |
| Hardware Testing | ⏳ Pending |

## Current Revision

This PCB is currently a **design-stage prototype**. It has not yet been fabricated, assembled, or electrically tested.

Hardware validation will be performed after manufacturing.

## Future Work

- Manufacture the first PCB revision
- Assemble components
- Verify 3.3 V power rail
- Test USB-to-UART communication
- Test native USB functionality
- Verify ESP32-S3 programming
- Test GPIO interfaces
- Test Wi-Fi and Bluetooth operation
- Revise the PCB based on physical testing

## Skills Demonstrated

`PCB Design` `ESP32-S3` `Embedded Systems` `PCB Routing` `Component Placement` `USB` `UART` `Power Distribution` `Hardware Design`

## Reference

The PCB layout was developed using the **Espressif ESP32-S3-DevKitM-1 reference schematic** as a technical reference.
