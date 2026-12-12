
---
Hardware V2.0
---

# Hardware V2.0

For a second version of my Motor Driver Subsystem, I would keep the Curiosity Nano microcontroller and the two-motor control design while improving the overall hardware layout, wiring, and troubleshooting capabilities. Throughout the project, I encountered several hardware challenges, including incorrect PCB footprints, pin mapping issues, and difficulties getting both motors to operate consistently. These experiences helped me identify changes that would make the subsystem easier to assemble, test, and maintain.


## Improve the Board Layout and Connections

One of the biggest changes I made to my project was moving to a breadboard for my project. The original PCB had footprint sizing and pin-hole compatibility issues, which made it difficult to properly connect several of the components. Rather than continue working with a board that could not accommodate the hardware correctly, I moved to a breadboard so I could make the necessary connections manually and have more flexibility when troubleshooting.

For a future version, I would improve the original PCB design by double-checking component footprints, pin spacing, and connector layouts before ordering the board. I would also make the connections between the Curiosity Nano and motor driver easier to access and identify.

## Improve Motor Control and Wiring

The subsystem uses the Curiosity Nano to control two DC motors through an H-bridge motor driver. The four motor control signals are connected to the microcontroller as follows:

- RA0: Motor A Reverse
- RA1: Motor A Forward
- RA2: Motor B Reverse
- RB0: Motor B Forward

These connections allow the microcontroller to control the direction of both motors independently.

One of the biggest challenges I experienced was making sure the connections between the Nano and the H-bridge were consistent. I consistantly encountered situations where some of the signal LEDs would turn on, showing that connections and signals were present, but the motors themselves would not operate. I also had difficulty getting both motors to turn on consistently.

To troubleshoot this, I simplified the connections between the H-bridge pins to isolate the problem and better understand how each connection affected motor operation. I also tested the motor connections independently of the Nano. When the H-bridge pins were connected directly to the motors for testing, the motors operated without requiring signals from the Nano. This helped confirm that the H-bridge was functioning and that the motor connections and pin assignments were correct. By separating the motor testing from the microcontroller control signals, I was able to narrow down the communication and connection issues between the Nano and H-bridge.

For a future version, I would make the motor control connections more organized and accessible so that individual signals could be tested without having to disconnect large portions of the circuit.

## Improve Debugging and Visual Indicators

One of the most important changes I made to the hardware was adding four additional LEDs to help with debugging. I added one LED near the voltage regulator and three LEDs connected to the forward and reverse control portions of the H-bridge.

These LEDs were primarily intended for debugging rather than serving as general status indicators. They allowed me to follow the signals being sent from the Nano and check whether those signals were reaching the H-bridge. The LED near the voltage regulator also provided a visual indication of the power supply operation.

Having these visual indicators made troubleshooting easier because I could observe whether the microcontroller was producing signals and whether the corresponding connections were responding. However, I also learned that an illuminated LED does not necessarily mean the motor is receiving enough power or that the H-bridge is successfully driving it. Even when the LEDs indicated that signals were present, I still experienced situations where the motors would not turn.

For a future version, I would keep the debugging LEDs but improve their labeling and placement. I would also consider adding dedicated testing points near the H-bridge inputs and motor outputs so I could compare the control signals with the actual motor output voltage. I would also improve how the boards all communicated to one another. another large issue i had, was making sure my board was reading signals from the main board. While my board was functioning, i noticed the minute the ribbon connector was put in place, it completely shut off my board. 

**<img width="1466" height="972" alt="image" src="https://github.com/user-attachments/assets/f6f170de-cb45-427f-804f-2df9648e07a3" />
**

## Improve Power Distribution and Protection

The subsystem receives power through a DC barrel jack, which supplies the motor driver and microcontroller. A fuse provides protection against excessive current, while the voltage regulation circuitry supplies the appropriate voltage to the low-power components.

For a future revision, I would improve the power distribution layout by making the motor supply and logic power connections easier to identify and test. I would also provide additional testing points to measure voltage drops when the motors are operating. This would make it easier to determine whether a motor is receiving enough voltage and current to function properly.

## Improve Communication Between Subsystems

Another important part of the project was connecting my motor driver board to Owen's PCB through a ribbon connector. This connection allows the two subsystems to work together so that movement commands can be communicated between the boards.

One of the challenges I encountered was getting the boards to communicate consistently. For a future version, I would establish and test the communication connections earlier in the design process. I would also clearly label the ribbon connector pins and verify that both boards use matching communication settings and signal assignments.

## Product Requirements

The Motor Driver Subsystem is designed to provide independent control of two DC motors for robot movement and navigation. The Curiosity Nano generates the motor control signals, while the H-bridge provides the motor-driving functionality. The subsystem also incorporates power protection, manual user input, debugging indicators, and communication connections to support integration with the other project boards.

For a future revision, my main priorities would be improving the PCB layout, making power and signal connections easier to troubleshoot, strengthening the emergency stop functionality, and ensuring reliable communication between subsystems.
