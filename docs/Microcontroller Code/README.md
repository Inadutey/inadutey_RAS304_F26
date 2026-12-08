# Motor Driver Subsystem: Microcontroller Code

## Overview

This firmware verifies the functionality of the Motor Driver Subsystem PCB. It runs on the **PIC18F57Q43** microcontroller and controls the motor driver through four control signals, one for each direction (forward and reverse) of Motor A and Motor B.

On power-up, the firmware starts the microcontroller board and then responds to the signal from the robot's MASTER controller. When the MASTER signal is active, the system causes the motors to move forward. When it is inactive, all motor outputs are turned off. Conflicting driver inputs are never enabled at the same time.

## Development Environment

| Item | Details |
|---|---|
| Microcontroller | PIC18F57Q43 |
| Motor driver | FAN8100N |
| IDE / Compiler | MPLAB X IDE, XC8 |
| Configuration tool | MPLAB Code Configurator (MCC) |
| Programmer | [MP LAB IDE] |

## Pin Assignments

| Function | PIC Pin | Direction | Connected To |
| Function | PIC Pin | Nano Pin | Direction | Connected To |
|---|---|---|---|---|
| Motor A Forward | RA1 | 41 | Output | FAN8100N FORWARDA (pin 11) |
| Motor A Reverse | RA0 | 42 | Output | FAN8100N REVERSEA (pin 12) |
| Motor B Forward | RB0 | 39 | Output | FAN8100N FORWARDB (pin 2) |
| Motor B Reverse | RA2 | 40 | Output | FAN8100N REVERSEB (pin 1) |
| Status LED | RF3 | 28 | Output | Red LED D9 through 10kΩ resistor R9 |
| MASTER signal | RC7 | 19 | Input | Owen's MASTER board, through team ribbon connector |

Pin assignments were verified against the schematic and the FAN8100N datasheet.

## MASTER Board Interface

The MASTER controller sends a single digital signal to the PIC. The firmware polls it continuously in the main loop and debounces it by requiring two identical reads 5 ms apart.

| MASTER Signal | Motor A | Motor B | Status LED |
|---|---|---|---|
| Active (high) | Forward | Forward | On |
| Inactive (low) | Off | Off | Off |


## How the Code Works

### Program Flow

1. Power on and MCC initializes all peripherals.
2. All motor outputs are set low (motors disabled).
3. The status LED flashes three times.
4. The motor driver test sequence runs once.
5. The main loop continuously reads the MASTER signal and drives the motor outputs to match.

### System Initialization

When power is applied, the firmware initializes all peripherals using MCC-generated configuration files and immediately disables all motor outputs, preventing unintended motor movement during startup.

### Startup Verification

The status LED flashes three times (300 ms on, 300 ms off) to indicate successful initialization of the microcontroller and the motor driver subsystem.

### Motor Driver Test Sequence

To verify correct PCB operation, the firmware sequentially activates:

1. Motor A Forward
2. Motor A Reverse
3. Motor B Forward
4. Motor B Reverse

Each output is enabled for approximately 1.5 seconds and then turned off, with a 1 second pause between outputs. This confirms proper routing between the nano system and the motor driver. The test runs once on every boot.

### Motor Control

Motors are driven with simple on/off control (no PWM), so motor speed is fixed.

## Safety Features

- **Outputs disabled before changes.** All outputs are turned off before any motor output is enabled, so the forward and reverse inputs of a channel are never active together. This protects the motor driver and motors from damage.
- **Dead time.** A 10 ms delay with all outputs off is inserted before the motors are enabled.
- **Safe startup state.** All outputs are set low immediately after initialization and stay low until the firmware enables them.
- **Input debouncing.** A command is accepted only if the MASTER signal reads the same on two consecutive samples 5 ms apart.
- **Default to stopped.** Any time the MASTER signal is not active, all motor outputs are off.

## Build and Flash Instructions

1. Open the project in MPLAB X IDE.
2. Connect the programmer to the PCB's programming header and apply power.
3. Select the PIC18F57Q43 and the connected programmer in project properties.
4. Click **Make and Program Device**.
5. Confirm the status LED flashes three times after reset.

## Verification Results

Testing confirmed that:

- The PIC18F57Q43 programmed successfully through MPLAB X.
- All motor control signals reached the FAN8100N as expected.
- The status LED operated correctly during startup.
- Motor outputs responded correctly to commanded states.
- The subsystem successfully interfaces with the robot control architecture.

## Troubleshooting

| Symptom | Check |
|---|---|
| LED never flashes | Programming succeeded, power supply, clock configuration |
| Test sequence runs but a motor doesn't move | Motor supply voltage, FAN8100N connections, motor wiring |
| Motors don't respond to MASTER | MASTER signal pin, having the signals connect and communicate to the motors causing them to move |

## Final image(Breadboard)
<img width="1664" height="1022" alt="image" src="https://github.com/user-attachments/assets/a7af948a-d519-463e-84b9-0d168ed1f7df" />
