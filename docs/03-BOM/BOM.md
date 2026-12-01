---
title: Motor Driver Subsystem Bill of Materials
tags:
- Motor Driver Subsystem
- Open Field Project
- Embedded Systems
- PIC18F57Q43
- Motor Control
- Encoder Feedback
- H-Bridge Driver
- DC Gear Motors
- Robotics
- Mechatronics
- PCB Design
- Electrical Engineering
---

## Overview
The Bill of Materials (BOM) provides a complete list of the components used in the Motor Driver Subsystem of the Open Field. This subsystem is responsible for controlling the movement of the robot by supplying power to two DC drive motors, regulating voltage for control electronics, processing encoder feedback, and protecting the circuit from electrical faults.

The design utilizes two 12 V DC gear motors with integrated magnetic encoders, allowing the system to generate motion while monitoring motor speed and rotational position. A PIC18F57Q43 Curiosity Nano development board serves as the subsystem controller, while the FAN8100N dual H-bridge motor driver enables bidirectional motor operation. An LM7805 voltage regulator provides a stable 5 V supply for logic components, and a fast-acting fuse protects the system against overcurrent conditions.

The BOM table below contains component descriptions, manufacturer information, vendor references, datasheet links, and schematic designators to ensure complete traceability between the subsystem design and its physical implementation.

### Key Features of the Subsystem

* **Dual DC Motor Control:** Independently drives two geared DC motors used for robotic movement.
* **Encoder Feedback Integration:** Supports motor speed and position monitoring through magnetic encoders.
* **Microcontroller-Based Operation:** Uses a PIC18F57Q43 Curiosity Nano to execute motor control and feedback processing.
* **Bidirectional Motion Control:** FAN8100N H-bridge enables forward and reverse motor operation.
* **Regulated Logic Power:** LM7805 provides a stable 5 V supply for control electronics.
* **Electrical Protection:** Fast-acting fuse protects the subsystem from overcurrent conditions.
* **Future Closed-Loop Capability:** Encoder feedback can be utilized for speed regulation and position control algorithms.

### Design Rationale
The Motor Driver Subsystem was designed to provide a reliable and cost-effective solution for controlling the robotic platform's drive motors. The encoder-equipped gear motors were selected because they offer sufficient torque while enabling feedback-based control. The PIC18F57Q43 Curiosity Nano provides an accessible development platform for handling motor control and encoder inputs. The FAN8100N supplies efficient bidirectional motor drive functionality, while the LM7805 ensures stable operation of logic devices. Together, these components create a subsystem capable of supporting both current motor control requirements and future closed-loop control implementations.

### Cost Summary
The total estimated cost of the Motor Driver Subsystem is $32.70, but all the parts were provided thorugh the class supplies. Most of the subsystem cost is associated with the two encoder-equipped DC gear motors and the microcontroller development board, which provide the core motion and control functionality. Supporting components such as the motor driver, voltage regulator, and fuse contribute minimal additional cost while significantly improving system reliability and safety.

## Bill of Materials

*Table 1: Bill of materials for the Motor Driver Subsystem.*

| **Part Name/Description** | **Qty** | **Unit Cost** | **Total Cost** | **Manufacture** | **Manufacturer #** | **Vendor Link** | **Datasheet Link** | **Schematic Reference Designators** |
|:--------------------|:----|:---------------|:-----|:--------|:-----|:-----|:----|:-----|
| 25Dx54L 12V DC Gear Motor with Magnetic Encoder, 108 RPM (1:78 gear ratio, 11 PPR encoder) | 2 | $9.75 | $19.50 | E-S Motor | 25SG-370CA-78-EN | [RobotShop](https://www.robotshop.com/products/e-s-motor-25dx54l-12v-gear-motor-with-magnetic-encoder-108-rpm) | [product page / specs](https://www.robotshop.com/products/e-s-motor-25dx54l-12v-gear-motor-with-magnetic-encoder-108-rpm) | M1 and M2 |
| 2 A Fast-Acting Glass Cartridge Fuse, 250 VAC / 75 VDC, 5 x 20 mm | 1 | $0.48 | $0.48 | Littelfuse | 0217002.MXP | [DigiKey](https://www.digikey.com/en/products/detail/littelfuse-inc/0217002-MXP/777545) | [datasheet on DigiKey page](https://www.digikey.com/en/products/detail/littelfuse-inc/0217002-MXP/777545) | F1 |
| PIC18F57Q43 Curiosity Nano Evaluation Kit (microcontroller board) | 1 | $10.19 | $10.19 | Microchip | DM164150 | [DigiKey](https://www.digikey.com/en/products/detail/microchip-technology/DM164150/11586705) | [Microchip product page / user guide](https://www.microchip.com/Developmenttools/ProductDetails/DM164150) | Nano |
| Low Voltage / Low Saturation 2-Channel H-Bridge DC Motor Driver, 12-DIP package | 1 | $0.73 | $0.73 | Fairchild Semiconductor (now onsemi) | FAN8100N | [ICHome](https://ichome.com/product-detail/chip/fan8100n) | [datasheet link](https://static.datasheets.com/doc/25306694-fairchild-fan8100n-ds.pdf) | H Bridge MN |
| LM7805 5 V Positive Linear Voltage Regulator, 1.5 A, TO-220-3 package | 1 | $1.80 | $1.80 | Texas Instruments | LM7805CT/NOPB | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/LM7805CT-NOPB/3901929) | [datasheet on DigiKey page](https://www.digikey.com/en/products/detail/texas-instruments/LM7805CT-NOPB/3901929) | U3 |
| | | | **Total: $32.70** | | | | | |

Note: Setting it up as a table is nice because it is completely viewable without scaling issues. <ins>Downside</ins> is that you have to do the math.



