# Featured Engineering Projects

Hands-on R&D, power electronics, control, and embedded systems projects spanning circuit simulation, component sizing, real-time firmware, and hardware verification.

---

## Project Index

| # | Project | Focus Areas | Key Specs & Highlights | Folder |
| :--- | :--- | :--- | :--- | :--- |
| 01 | **UnitySync: Dual-Core Edge Computing Framework for PFC & LDM** | Embedded C, FreeRTOS, ESP32, Power Factor Correction, Load Demand Management | Dual-core real-time task isolation, 5 kHz ADC sampling, sub-cycle power factor correction, hysteresis-based load demand control | `./01_UnitySync_ESP32_FreeRTOS/` |
| 02 | **5kW Grid-Tied Rooftop Solar PV EV Charging Station** | MATLAB/Simulink, Power Converters, Component Sizing, Worst-Case Derating | SEPIC DC-DC converter & bidirectional grid-interface modeling, multi-mode power flow validation, BOM & thermal/voltage derating | `./02_5kW_PV_EV_Charger_Simulink/` |
| 03 | **Industrial Thermal Relay Control System** | Relay Logic, Hardware Interlocks, Motor Sequencing, Thermal Management | Automated sequencing and hardware interlocks across cooling tank, hot water tank, and cooling tower pump motors | `./03_ESAB_Thermal_Relay_Control/` |
| 04 | **Embedded Sensor Integration & Edge Data Logging System** | Embedded C, I2C/SPI, FSM, DSO Verification | Interrupt-driven finite state machine, debouncing/ring buffers, oscilloscope timing/signal integrity checks, UART/cloud logging | `./04_Embedded_Occupancy_FSM/` |

---

## How Each Project Folder Is Organized
* `README.md` — Problem statement, system architecture, key equations/parameters, and test/verification summary
* `code/` or `models/` — Firmware source files, scripts, or simulation models
* `docs/` or `assets/` — Block diagrams, schematics, BOMs, and scope/simulation captures