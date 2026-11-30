# Embedded Sensor Integration & Edge Data Logging System

Interrupt-driven embedded C firmware and hardware verification prototype for bidirectional occupancy tracking and sensor/edge data logging.

---

## Overview

- **Firmware:** Embedded C, interrupt handling, Finite State Machine (FSM), debouncing/buffering
- **Interfaces:** Microcontroller peripherals, I2C/SPI sensor integration, UART/logging pipeline
- **Verification:** Digital Storage Oscilloscope (DSO) timing and signal integrity checks

---

## Key Functional Elements

- **Event & State Logic:** Uses interrupts and an FSM to track entry/exit states and filter noisy sensor transitions.
- **Benchtop Verification:** Checked signal timing and bus/peripheral behavior using a DSO during bring-up.

---

## Folder Contents

- `code/` — Embedded C source files and FSM logic
- `docs/` — Pinout/wiring notes, DSO capture notes, and test observations