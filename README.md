# ESP32-C3-Mini-Custom
Custom 4-layer ESP32-C3 Mini development board featuring USB-C, native USB, onboard power regulation and GPIO breakout, designed using eSim by FOSSEE, IIT Bombay.

<p align="center">
  <img src="images/ESP32-C3-MINI_logo.svg" width="120">
</p>

<h1 align="center">ESP32-C3 Mini Custom</h1>

<p align="center">
  A custom 4-layer ESP32-C3 development board designed using eSim.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MCU-ESP32--C3-red">
  <img src="https://img.shields.io/badge/PCB-4%20Layers-blue">
  <img src="https://img.shields.io/badge/EDA-eSim-orange">
  <img src="https://img.shields.io/badge/Architecture-RISC--V-purple">
  <img src="https://img.shields.io/badge/Status-Design%20Prototype-green">
</p>

<p align="center">
  <img src="images/3D_Front.webp" width="48%">
  <img src="images/3D-Back.webp" width="48%">
</p>

## Overview

ESP32-C3 Mini Custom is a compact, custom-designed
development board based on the ESP32-C3-WROOM-02 module.

The project was developed to explore embedded hardware
design, multilayer PCB routing, power distribution,
USB interfacing and RF-aware PCB layout.

The complete PCB was designed using eSim, developed
by FOSSEE at IIT Bombay.

This repository contains the original design files,
schematics, PCB layouts, design history, verification
screenshots and 3D visualizations.

## Key Features

- ESP32-C3-WROOM-02 module
- 32-bit RISC-V processor
- 2.4 GHz Wi-Fi
- Bluetooth Low Energy
- Four-layer PCB architecture
- USB Type-C interface
- Native USB Serial/JTAG interface
- Onboard 3.3V LDO regulator
- USB ESD protection
- Dedicated BOOT and RESET buttons
- Two 8-pin breakout headers
- Antenna keep-out region
- Internal ground planes
- Compact PCB form factor

## Hardware Specifications

| Parameter | Specification |
|---|---|
| Microcontroller module | ESP32-C3-WROOM-02 |
| Architecture | 32-bit RISC-V |
| Clock frequency | Up to 160 MHz |
| Wireless connectivity | Wi-Fi and BLE |
| USB connector | USB Type-C |
| USB input voltage | 5V |
| MCU operating voltage | 3.3V |
| PCB layers | 4 |
| Header pins | 16 |
| Design software | eSim |
| Developer | Divyansh Pandey |

## PCB Layer Configuration

The board uses a four-layer PCB configuration
with two internal ground layers.

| Layer | Function |
|---|---|
| F.Cu | Components, signals and power routing |
| In1.Cu | Ground plane |
| In2.Cu | Ground plane and selected signal routing |
| B.Cu | Signal routing and power distribution |

### Internal Layer 1

![Internal Layer 1](images/Layers%20%281%29.webp)

### Internal Layer 2

![Internal Layer 2](images/Layers%20%282%29.webp)

## Pinout

The following pinout is viewed from the front,
with the USB-C connector facing downward.

| Left Header | Right Header |
|---|---|
| 3.3V | 5V |
| GND | GND |
| EN | IO3 |
| IO4 | GND |
| IO5 | TXD |
| IO6 | RXD |
| IO7 | GND |
| IO9 | IO10 |

## Schematic Design

The schematic is divided into five functional blocks:

1. USB-C power and data interface
2. 3.3V LDO voltage regulator
3. ESP32-C3 microcontroller module
4. BOOT and RESET circuitry
5. GPIO breakout headers

![Schematic](images/SCHematics.webp)

[View complete schematic PDF](images/Schematic_C3%20mini.pdf)

## PCB Layout

The PCB layout incorporates internal ground planes,
power distribution zones, compact component placement
and an antenna keep-out region.

![PCB Layout](images/PCNB%20Editor.webp)

## 3D Visualization

### Front View

![Front View](images/3D_Front.webp)

### Back View

![Back View](images/3D-Back.webp)

### Bare PCB View

![Bare PCB](images/3D_no%20Components.webp)

### Side View

![Side View](images/SIDE%20View.webp)

### USB-C Interface

![USB Side](images/USB%20Side.webp)

## Design Verification

### Electrical Rules Check (ERC)

- Reported errors: 0
- Reported warnings: 0

![ERC](images/ERC_Check.webp)

### Design Rules Check (DRC)

- Reported errors: 0
- Reported warnings: 0
- Unconnected items: 0
- Excluded warning: 1

The final DRC screenshot contains an excluded warning.
Ignored checks and exclusions should be reviewed
before fabrication.

![DRC](images/DRC_Check.webp)

## Design Evolution

The project underwent multiple iterations involving
routing corrections, via connectivity, copper zones,
silkscreen adjustments and design rule verification.

<p align="center">
  <img src="images/DRC_ERRORS%20%282%29.webp" width="48%">
  <img src="images/DRC_ERRORS%20%283%29.webp" width="48%">
</p>

![Design Refinement](images/DRC_ERRORS%20%281%29.webp)

## Design Tools

- eSim by FOSSEE, IIT Bombay
- Integrated KiCad-based PCB design environment
- Schematic editor
- Multilayer PCB editor
- ERC and DRC tools
- 3D PCB viewer

Learn more about eSim:
https://esim.fossee.in/

## Opening the Project

1. Clone or download this repository.
2. Install eSim and its required design tools.
3. Open the project file in the design environment.
4. Open the schematic or PCB editor.
5. Inspect the PCB layers and run ERC and DRC.

## Project Status

- [x] Schematic design
- [x] Component placement
- [x] Four-layer PCB routing
- [x] ERC verification
- [x] DRC verification with documented exclusion
- [x] 3D visualization
- [ ] Manufacturing validation
- [ ] PCB fabrication and assembly
- [ ] Hardware bring-up
- [ ] USB, Wi-Fi and BLE testing

This project is currently a hardware design prototype.
Physical hardware performance has not yet been verified.

## Future Improvements

- PCB fabrication and assembly
- Power consumption characterization
- Wireless performance testing
- USB communication testing
- Hardware bring-up documentation
- Manufacturing files and BOM

## Acknowledgements

Special thanks to FOSSEE, IIT Bombay, for developing
and maintaining eSim and supporting accessible
electronics design tools.

## Author

**Divyansh Pandey**

Electrical Engineering | Embedded Systems |
Electronics | PCB Design | IoT

---

If you find this project useful, consider starring
the repository.
