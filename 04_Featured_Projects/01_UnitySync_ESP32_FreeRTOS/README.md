# UnitySync: Dual-Core Edge Computing Framework for Power Factor Control and Load Demand Management

Dual-core ESP32 FreeRTOS embedded architecture and MATLAB/Simulink modeling framework integrating **solar**, **wind**, and **utility grid (thermal and nuclear)** energy sources with power factor control and load demand management.

---

## Overview

- **Platform & Tools:** ESP32, FreeRTOS, Embedded C/C++, MATLAB/Simulink (2024b)
- **Energy Sources:** Solar, Wind, and Utility Grid (Thermal & Nuclear)
- **Status:** Conference presentation & *IEEE Access* submission

---

## Architecture & Key Modules

- **Dual-Core Task Separation (FreeRTOS):** Separates time-sensitive sensing/control execution from supervisory load management and reporting tasks.
- **Power Factor Control & Load Demand Management:** Coordinates reactive compensation/switching and load demand balancing across hybrid energy sources.
- **Simulation & Validation:** Models control logic and multi-source behavior in MATLAB/Simulink alongside benchtop verification.

---

## Folder Contents

- `code/` — Firmware source files and configuration headers
- `models/` — MATLAB/Simulink simulation files
- `docs/` — Block diagrams, test notes, and reference figures