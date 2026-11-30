# Research & R&D Initiatives

Academic research, conference/journal work, and applied R&D studies spanning dual-core embedded control, multi-source power/load management, and converter sizing & derating analysis.

---

## Research & R&D Highlights

### 1. UnitySync: Dual-Core Edge Computing Framework for Power Factor Control and Load Demand Management
**Focus:** Embedded C/C++, FreeRTOS (ESP32), MATLAB/Simulink (2024b), Power Factor Control, Load Demand Management  
**Status:** Conference Presentation & *IEEE Access* Submission

- **System Concept:** Designed a dual-core edge computing framework on ESP32 using FreeRTOS to separate real-time control/sensing tasks from load management and telemetry workflows.
- **Multi-Source Integration:** Modeled and integrated **solar**, **wind**, and **utility grid (thermal and nuclear)** energy stages alongside load demand management and power factor control logic.
- **Simulation & Validation:** Built and tested control behavior in **MATLAB/Simulink** and evaluated hardware/firmware operation across sensing, switching, and load-balancing scenarios.

---

### 2. 5kW Grid-Tied Rooftop Solar PV EV Charging Power Stage *(MSME R&D Initiative)*
**Focus:** Power Converter Sizing, Worst-Case Derating Analysis (<70% WCA), Bill of Materials (BOM), MATLAB/Simulink  
**Context:** College R&D Faculty Collaboration (MSME-backed initiative)

- **Analytical & System Sizing:** Derived calculations for busbars, cables, battery bank sizing, solar PV array specifications/unit counts, and power converter stage parameters.
- **Reliability & Derating:** Applied **66% component derating** (within a **<70% worst-case analysis** limit) to account for thermal and electrical stress margins.
- **Design Documentation:** Prepared structured Bill of Materials (BOM) specifications and simulation/sizing checks for the charging power stage.

---

## Key Research Themes
- **Real-Time Embedded Control:** Partitioning deterministic control loops from supervisory and communication tasks using RTOS primitives.
- **Power & Energy System Modeling:** Combining analytical sizing equations with simulation tools (MATLAB/Simulink, LTspice) to study operating modes and margins.
- **Reliability & Derating Mindset:** Enforcing component derating and structured documentation to bridge lab prototypes toward practical hardware.