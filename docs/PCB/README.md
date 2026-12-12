# Motor Drive Subsystem PCB

## Description

This is the custom PCB for the **Motor Drive Subsystem** of **Project Open Field**, a landscaping robot platform. The board is responsible for the robot's movement. It takes power from a single barrel-jack input, protects the circuit, regulates a 5 V logic supply, and drives two DC gear motors under the control of a PIC18F57Q43 microcontroller.

The subsystem is built around a PIC18F57Q43 Curiosity Nano that sends direction commands to a FAN8100N dual H-bridge, allowing each motor to run forward or in reverse independently. The motors are equipped with magnetic encoders, so the board is ready for speed and position feedback as the project moves toward closed-loop control.

**Designed with:** KiCad

---

## Key Features

- **Dual motor drive:** Independent forward and reverse control of two DC gear motors through a FAN8100N H-bridge.
- **Microcontroller-based control:** PIC18F57Q43 Curiosity Nano handles motor commands and communication with the rest of the robot.
- **Encoder-ready:** Designed to support the motors' integrated magnetic encoders for future speed regulation and position control.
- **Regulated logic power:** An LM7805 regulator supplies a stable 5 V rail for the control electronics.
- **Overcurrent protection:** A 2 A fast-acting fuse on the input protects the board and the power source.
- **Power switching and indication:** An on-board switch controls power, and LEDs provide power and status indication.
- **Team interface connector:** A ribbon connector links the board to the other subsystems for communication and shared power/ground.


**Motor Drive PCB** This PCB is for the Motor Driver Subsystem of the Landscaping Project Robot



**Designed with:** [KiCad ]

---

<img width="1152" height="1166" alt="image" src="https://github.com/user-attachments/assets/180f4a7e-e227-443c-844a-ab77d6a58426" />

### Updated PCB layout ( Breadboard)

<img width="1606" height="1026" alt="image" src="https://github.com/user-attachments/assets/c154f5b4-5e55-4ae4-bf62-87c117be1560" />


---
### Final Code
[Motor driver code](https://docs.google.com/document/d/136r8nRchcWCZD-_I6G8N8wtLlH23gcVth2yY_r8IQ3w/edit?tab=t.0)


