# ESP32-S3 Custom Development Board

A custom **4-layer ESP32-S3 development board PCB** designed for embedded-system development and prototyping.

The PCB layout was developed using the **Espressif ESP32-S3-DevKitM-1 reference schematic** as a technical reference. The project was created to gain practical experience in multi-layer PCB design, component placement, routing, power distribution, and embedded hardware development.

> **Status:** PCB design completed. Manufacturing and physical hardware validation are pending.

---

## PCB Preview

<table>
  <tr>
    <td align="center"><strong>Top Layer</strong></td>
    <td align="center"><strong>Bottom Layer</strong></td>
  </tr>
  <tr>
    <td><img src="Images/ESP32_S3_Top_Layer.png" alt="ESP32-S3 Top Layer" width="400"></td>
    <td><img src="Images/ESP32_S3_Bottom_Layer.png" alt="ESP32-S3 Bottom Layer" width="400"></td>
  </tr>
</table>

### Schematic

![ESP32-S3 Schematic](Images/ESP32_S3_Schematic.png)

---

## Main Features

* ESP32-S3-MINI-1 module
* 4-layer PCB design
* Single USB interface for power/programming/communication
* CP2102N USB-to-UART interface
* 3.3 V regulated power supply
* BOOT and RESET controls
* RGB status LED
* GPIO breakout headers
* Power filtering and decoupling
* USB protection circuitry
* Multi-layer signal and power routing

---

## Main Hardware

| Component       | Function                                 |
| --------------- | ---------------------------------------- |
| ESP32-S3-MINI-1 | Main microcontroller module              |
| CP2102N         | USB-to-UART communication                |
| SGM2212-3.3     | 3.3 V voltage regulator                  |
| SK68XXMINI-HS   | RGB status LED                           |
| USB Connector   | Power, programming and communication     |
| GPIO Headers    | External GPIO and peripheral connections |

---

## 4-Layer PCB Design

The board was implemented as a **4-layer PCB** to provide better routing organization, power distribution, and grounding.

The design process included:

* Component placement
* Multi-layer signal routing
* Power and ground distribution
* USB interface routing
* GPIO breakout routing
* Decoupling and protection component placement
* Design-rule checking

---

## Interfaces

The ESP32-S3 GPIO headers allow connection to sensors, actuators, displays, and other external modules.

Depending on firmware configuration, the board can support:

* UART
* SPI
* I²C
* GPIO
* Wi-Fi
* Bluetooth Low Energy

---

## Project Status

| Stage               | Status                 |
| ------------------- | ---------------------- |
| Schematic Study     | ✅ Complete             |
| Component Placement | ✅ Complete             |
| 4-Layer PCB Layout  | ✅ Complete             |
| PCB Routing         | ✅ Complete             |
| Manufacturing       | ❌ Not yet manufactured |
| Assembly            | ⏳ Pending              |
| Hardware Testing    | ⏳ Pending              |

The current revision is a **design-stage prototype** and has not yet been physically manufactured or electrically validated.

---

## Future Work

* Manufacture the first PCB revision
* Assemble and inspect the board
* Verify the 3.3 V power rail
* Test USB-to-UART communication
* Verify ESP32-S3 programming
* Test GPIO interfaces
* Test Wi-Fi and Bluetooth functionality
* Revise the design based on hardware testing

---

## Skills Demonstrated

`4-Layer PCB Design` • `ESP32-S3` • `Embedded Systems` • `PCB Routing` • `Component Placement` • `USB` • `UART` • `Power Distribution` • `Hardware Design`

---

## Reference

The PCB layout was developed using the **Espressif ESP32-S3-DevKitM-1 reference schematic** as a technical reference.

The component placement and PCB routing were completed as part of my PCB design and learning process.
