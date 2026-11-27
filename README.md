# Project Arx — IoMT Wearable Firmware (Zephyr RTOS)

![Status](https://img.shields.io/badge/status-work%20in%20progress-yellow)
![RTOS](https://img.shields.io/badge/RTOS-Zephyr-7829F9)
![MCU](https://img.shields.io/badge/SoC-nRF52840-blue)

> [!IMPORTANT]
> **Status: Active Engineering Development (Target Freeze: 2027-02-21)**
> Core Zephyr threads, CI pipeline (`native_sim`), and fault diagnostics are actively being integrated.

## Overview
Production-oriented Zephyr RTOS firmware for a clinical vital-signs telemetry wearable (`xiao_ble` / nRF52840), focused on deterministic DSP filtering, field reliability, and formal power budgeting.

## Key Engineering Features
- **Signal Processing:** CMSIS-DSP LMS adaptive motion-artifact cancellation validated via unit tests on `native_sim`.
- **Fault Diagnostics:** Custom Cortex-M HardFault handler capturing `CFSR`, `HFSR`, `PC`, and `LR` into SPI FRAM via synchronous polling before reset.
- **Connectivity:** BLE 5.0 Connectionless Extended Advertising.
- **Power Engineering:** Formal Power Tree and state-based Power Budget (`Active`, `BLE Advertising`, `Sleep`).

## Repository Structure
- `/app`: Zephyr application source, Devicetree overlays, and `prj.conf`
- `/tests`: Unit tests targeting `native_sim`
- `/docs`: Thread/queue architecture, Power Tree, and Power Budget calculations

## Milestones
- [ ] GitHub Actions CI (`west build` for `xiao_ble` + `native_sim` LMS unit tests)
- [ ] Bare-metal SPI FRAM HardFault handler tested with induced exception
- [ ] Power Tree, state-based Power Budget, and battery life estimation
- [ ] Thread/message-queue architecture documentation
