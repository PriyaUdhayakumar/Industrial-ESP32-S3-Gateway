

# Industrial ESP32-S3 Gateway

An in-progress industrial IoT gateway hardware design based on the ESP32-S3-WROOM-1. The project is intended to connect industrial field signals and devices with an embedded controller.

## Project overview

The gateway is being designed around a 4-layer PCB, with separate field and logic grounds and support for common industrial interfaces.

## Planned interfaces and features

- **Power input:** 12–24 V DC input and 3.3 V logic power
- **RS485:** Half-duplex industrial serial communication
- **CAN:** Classical CAN interface
- **Analog inputs:** 0–10 V voltage input and 0–20 mA current input
- **Digital outputs:** Four output channels
- **RTC:** DS3231 real-time clock
- **Storage:** microSD card interface
- **Controller:** ESP32-S3-WROOM-1

## Design tools

- KiCad 9
- ESP32-S3-WROOM-1
- Custom project symbol and footprint libraries

## Repository contents

This repository contains the KiCad project, its schematic sheets, PCB layout, and project-specific libraries needed to open and continue the design.

## Project status

**Work in progress.** The schematic and PCB design are under development. This repository does not claim that the board has been fabricated, hardware-tested, or approved for production. Remaining design checks and manufacturing decisions will be documented as the project progresses.

## Future work

- Complete and review PCB routing
- Resolve remaining design-rule items after confirming the PCB manufacturer’s capabilities
- Perform final schematic and PCB reviews
- Fabricate and test the board
- Document test results and design revisions

