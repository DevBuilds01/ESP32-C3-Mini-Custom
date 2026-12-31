
<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/ESP32-C3-MINI_logo.svg" width="120">
</p>

<h1 align="center">ESP32-C3 Mini Custom</h1>

<p align="center">
  A custom 4-layer ESP32-C3 development board designed using eSim by FOSSEE, IIT Bombay.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MCU-ESP32--C3-red">
  <img src="https://img.shields.io/badge/PCB-4%20Layers-blue">
  <img src="https://img.shields.io/badge/EDA-eSim-orange">
  <img src="https://img.shields.io/badge/Architecture-RISC--V-purple">
  <img src="https://img.shields.io/badge/Status-Design%20Prototype-green">
  <img src="https://img.shields.io/badge/License-CERN--OHL--P--2.0-blue">
</p>

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/3D_Front.png" width="48%">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/3D-Back.png" width="48%">
</p>

---

## Overview

ESP32-C3 Mini Custom is a compact, custom-designed development board based on the ESP32-C3-WROOM-02 module.

The project was developed to explore embedded hardware design, multilayer PCB routing, power distribution, USB interfacing and RF-aware PCB layout.

The complete PCB was designed using eSim, developed by FOSSEE at IIT Bombay.

This repository contains the original design files, schematics, PCB layouts, design history, verification screenshots and 3D visualizations.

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

The board uses a four-layer PCB configuration with two internal ground layers.

| Layer | Function |
|---|---|
| F.Cu | Components, signals and power routing |
| In1.Cu | Ground plane |
| In2.Cu | Ground plane and selected signal routing |
| B.Cu | Signal routing and power distribution |

### Internal Layer 1 — In1.Cu

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/Layers (1).png" width="85%">
</p>

### Internal Layer 2 — In2.Cu

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/Layers (2).png" width="85%">
</p>

## Pinout

The following pinout is viewed from the front, with the USB-C connector facing downward.

| Left Header | Right Header |
|:---:|:---:|
| 3.3V | 5V |
| GND | GND |
| EN | IO3 |
| IO4 | GND |
| IO5 | TXD |
| IO6 | RXD |
| IO7 | GND |
| IO9 | IO10 |

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/3D_Front.png" width="75%">
</p>

## Schematic Design

The schematic is divided into five functional blocks:

1. USB-C power and data interface
2. 3.3V LDO voltage regulator
3. ESP32-C3 microcontroller module
4. BOOT and RESET circuitry
5. GPIO breakout headers

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/SCHematics.png" width="100%">
</p>

[View or download the complete schematic PDF](ESP32-C3 Mini Custom_eSIM/Images/Schematic_C3 mini.pdf)

## PCB Layout

The PCB layout incorporates internal ground planes, power distribution zones, compact component placement and an antenna keep-out region.

The design utilizes four copper layers to accommodate signal routing, power distribution and ground connectivity within a compact form factor.

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/PCB Editor.png" width="100%">
</p>

## 3D Visualization

### Front and Back View

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/3D_Front.png" width="48%">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/3D-Back.png" width="48%">
</p>

### Bare PCB View

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/3D_no Components.png" width="85%">
</p>

### Side View

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/SIDE View.png" width="100%">
</p>

### USB-C Interface

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/USB Side.png" width="100%">
</p>

## Design Verification

### Electrical Rules Check (ERC)

| Parameter | Result |
|---|---:|
| Reported errors | 0 |
| Reported warnings | 0 |
| Ignored tests | 4 |

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/ERC_Check.png" width="100%">
</p>

### Design Rules Check (DRC)

| Parameter | Result |
|---|---:|
| Reported errors | 0 |
| Reported warnings | 0 |
| Unconnected items | 0 |
| Excluded warnings | 1 |
| Ignored tests | 3 |
| Total pads | 143 |
| Total vias | 30 |
| Track segments | 321 |
| Total nets | 29 |
| Unrouted connections | 0 |

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/DRC_Check.png" width="100%">
</p>

> [!NOTE]
> The final DRC screenshot contains one excluded warning and three ignored tests. Schematic parity was not run in the final screenshot. These checks and exclusions should be reviewed before fabrication. Successful ERC and DRC verification does not independently guarantee physical hardware functionality.

## Design Evolution

The project underwent multiple design iterations involving routing corrections, via connectivity, copper zones, silkscreen adjustments and design rule verification.

The following screenshots document the progression from initial design errors to the final PCB layout.

### Initial Routing and Connectivity Errors

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/DRC_ERRORS (2).png" width="100%">
</p>

### Routing Corrections and Via Optimization

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/DRC_ERRORS (3).png" width="100%">
</p>

### Final Design Refinement

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/DRC_ERRORS (1).png" width="100%">
</p>

## Design Tools

The entire PCB was designed using eSim by FOSSEE, IIT Bombay.

The following tools and features were utilized:

- eSim electronics design environment
- Integrated KiCad-based PCB design tools
- Schematic editor
- Multilayer PCB editor
- Copper zone manager
- Electrical Rules Checker (ERC)
- Design Rules Checker (DRC)
- 3D PCB viewer

<p align="center">
  <img src="ESP32-C3 Mini Custom_eSIM/Images/eSIM_View.png" width="100%">
</p>

Learn more about eSim:

- [Official eSim Website](https://esim.fossee.in/)
- [FOSSEE, IIT Bombay](https://fossee.in/)

## Repository Structure

```text
ESP32-C3-Mini-Custom/
│
├── ESP32-C3 Mini Custom_eSIM/
│   │
│   ├── PCB project files
│   ├── Schematic files
│   ├── PCB layout files
│   │
│   ├── history/
│   │   └── Previous design iterations
│   │
│   └── images/
│       ├── 3D renders
│       ├── PCB layout screenshots
│       ├── Schematic screenshots
│       ├── ERC and DRC reports
│       ├── Internal copper layers
│       └── Schematic PDF
│
└── README.md
```

## Opening the Project

### Method 1: Download ZIP

1. Click the green **Code** button on this repository.
2. Select **Download ZIP**.
3. Extract the downloaded ZIP file.
4. Open the `ESP32-C3 Mini Custom_eSIM` folder.
5. Open the project file using eSim.
6. Open the schematic or PCB editor.

### Method 2: Clone the Repository

```bash
git clone https://github.com/DevBuilds01/ESP32-C3-Mini-Custom.git
```

Navigate to the project folder and open the project using eSim and its integrated PCB design environment.

## Project Status

- [x] Schematic design
- [x] Component selection
- [x] Component placement
- [x] Four-layer PCB routing
- [x] Internal ground plane configuration
- [x] Power distribution routing
- [x] ERC verification
- [x] DRC verification with documented exclusion
- [x] 3D visualization
- [x] Design documentation
- [ ] Manufacturing validation
- [ ] Gerber and manufacturing file release
- [ ] PCB fabrication and assembly
- [ ] Hardware bring-up
- [ ] USB communication testing
- [ ] Wi-Fi and BLE testing
- [ ] Power consumption characterization

> [!IMPORTANT]
> This project is currently a hardware design prototype. Physical hardware performance has not yet been verified.

## Future Improvements

- PCB fabrication and assembly
- Manufacturing file generation
- Bill of Materials (BOM)
- Component placement files
- Power consumption characterization
- Wireless performance testing
- USB communication testing
- Hardware bring-up documentation
- Further PCB size optimization

## Applications

Potential applications of this development board include:

- Internet of Things (IoT)
- Embedded systems development
- Wireless sensor networks
- Home automation
- Robotics
- BLE-enabled devices
- Educational electronics projects
- Rapid hardware prototyping


## License

Copyright © 2026 Divyansh Pandey.

SPDX-License-Identifier: CERN-OHL-P-2.0

The original hardware design files of this project are
licensed under the CERN Open Hardware Licence Version 2
— Permissive (CERN-OHL-P-2.0).

You are permitted to use, study, modify, manufacture
and distribute this hardware design, including for
commercial purposes, subject to the license terms.

See the [LICENSE](LICENSE) file for complete details.

This hardware is provided without warranty.

Third-party components, libraries and assets remain
subject to their respective licenses.

## Acknowledgements

Special thanks to **FOSSEE, IIT Bombay**, for developing and maintaining eSim and supporting accessible, open-source electronics design tools.

This project represents an independent effort to explore practical multilayer PCB design, embedded hardware development and electronics engineering using open-source design tools.

## Author

**Divyansh Pandey**

Electrical Engineering | Embedded Systems | Electronics | PCB Design | IoT

[![GitHub](https://img.shields.io/badge/GitHub-DevBuilds01-181717?style=for-the-badge&logo=github)](https://github.com/DevBuilds01)

---

<p align="center">
  Designed using eSim | FOSSEE | IIT Bombay
</p>

<p align="center">
  If you find this project useful, consider giving it a star.
</p>
