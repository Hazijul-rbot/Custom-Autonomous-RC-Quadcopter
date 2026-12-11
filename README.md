<div align="center">

# 🚁 Custom UAV Platform & Autonomous Systems Testbed

**An end-to-end unmanned aerial vehicle platform featuring a custom 2.4 GHz ESP32/nRF24L01+ TX-RX link, KiCad PCB design, custom 3D CAD airframe, and ArduPilot flight control — actively expanding toward onboard autonomy with ROS 2.**

[![MCU](https://img.shields.io/badge/MCU-ESP32--WROOM--32E-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](#1-custom-24-ghz-tx-rx-system)
[![EDA](https://img.shields.io/badge/PCB-KiCad%202--Layer-314CB0?style=for-the-badge&logo=kicad&logoColor=white)](#1-custom-24-ghz-tx-rx-system)
[![CAD](https://img.shields.io/badge/CAD-Fusion%20360-F59E0B?style=for-the-badge&logo=autodesk&logoColor=white)](#2-airframe-engineering-f450-testbed--custom-cad)
[![Flight Stack](https://img.shields.io/badge/Flight%20Stack-ArduPilot%20%7C%20SBUS-007ACC?style=for-the-badge)](#3-flight-controller--mission-planner-configuration)
[![Autonomy](https://img.shields.io/badge/In%20Progress-ROS%202%20Autonomy-22314E?style=for-the-badge&logo=ros&logoColor=white)](#-phase-2-autonomous-navigation-with-ros-2-in-progress)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-111827?style=for-the-badge)](#-license)

[Overview](#-project-overview) • [System Architecture](#-system-architecture) • [Control Flow](#-signal--failsafe-pipeline) • [Completed Work](#-phase-1-completed-subsystems) • [ROS 2 Roadmap](#-phase-2-autonomous-navigation-with-ros-2-in-progress) • [Repository Layout](#-repository-structure)

</div>

---

> [!IMPORTANT]
> **Development Status:** This repository is being published incrementally. **Phase 1** (custom TX-RX PCB & firmware, custom 3D CAD airframe, F450 testbed integration, and Mission Planner configuration) is complete and uploaded. **Phase 2** (onboard companion computing and autonomous navigation using **ROS 2**) is currently under active development.

---

## 🎯 Project Overview

This project documents the design, fabrication, and integration of a full-stack quadcopter platform built from the ground up. Rather than relying on off-the-shelf RC radios or black-box consumer drones, every core subsystem—from the **2.4 GHz RF link and custom gamepad PCB** to the **3D-modeled airframe** and **flight controller tuning**—is engineered and validated on the bench.

To accelerate safe hardware-in-the-loop iteration, initial flight testing and PID/sensor calibration are conducted on a **readymade F450 quadcopter frame**, while a **custom 3D CAD airframe** is developed in parallel for future manufacturing. The platform serves as a modular testbed for transitioning from manual stabilized flight to **ROS 2–based autonomous navigation**.

---

```mermaid
flowchart TB
    subgraph GS["🎮 Ground Segment (Custom TX)"]
        direction LR
        JOY["Dual 2-Axis Joysticks<br/>(4x ADC1)"] --> ESP_TX["ESP32-WROOM-32E"]
        SW["ARM & MODE Toggles"] --> ESP_TX
        ESP_TX <--> OLED["0.96 in I2C OLED<br/>+ Status LEDs / Buzzer"]
        ESP_TX <--> NRF_TX["nRF24L01+ PA/LNA<br/>(2.4 GHz SMA)"]
    end

    NRF_TX -. "2.4 GHz RF Link<br/>(6-Channel Packet)" .-> NRF_RX

    subgraph UAV["🚁 Airframe Segment (F450 Testbed / Custom CAD)"]
        direction TB
        subgraph RX_MOD["Custom Receiver"]
            NRF_RX["nRF24L01+ PA/LNA"] <--> ESP_RX["ESP32 Receiver<br/>(1s Failsafe)"]
        end

        ESP_RX -- "Inverted SBUS<br/>(Serial2)" --> FC["Radiolink Crossflight FC<br/>(ArduCopter)"]
        PWR["3S 11.1V LiPo<br/>+ Power Module"] --> FC
        FC -- "PWM / ESC Signals" --> MOT["4x 1400KV BLDC Motors<br/>(Quad-X)"]
    end

    subgraph AUTO["🧠 Phase 2: Autonomy Layer (In Progress)"]
        direction LR
        COMP["Companion Computer<br/>(ROS 2 / MAVROS)"] <--> |"MAVLink (UART)"| FC
        SENS["GPS (NEO-6M) &<br/>Onboard Sensors"] --> COMP
    end

    style AUTO stroke-dasharray: 5 5
```


## 🔄 Signal & Failsafe Pipeline

```mermaid
flowchart LR
    A["Joystick ADC1<br/>& Switch Inputs"] --> B["Deadzone & Scaling<br/>(1000–2000 µs)"]
    B --> C["nRF24L01+ TX<br/>Binary Struct"]
    C -. "2.4 GHz" .-> D{"Packet Received<br/>within 1.0s?"}
    D -- "Yes" --> E["Map to SBUS<br/>(172–1811)"]
    D -- "No (Link Loss)" --> F["Trigger Failsafe<br/>(Throttle Min / Land)"]
    E --> G["Crossflight FC<br/>(ArduCopter EKF)"]
    F --> G
    G --> H["Stabilize / AltHold<br/>Motor Mixing"]
```

---

## 📸 Visual Showcase

<table>
  <tr>
    <th width="50%">Custom TX PCB (Top)</th>
    <th width="50%">Custom TX 3D Render</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/images/tx_pcb_top.png" height="260" alt="TX PCB Top"><br>
      <em>2-layer 150 × 112 mm KiCad gamepad layout</em>
    </td>
    <td align="center">
      <img src="docs/images/tx_3d_front.png" height="260" alt="TX 3D"><br>
      <em>Ergonomic controller form factor</em>
    </td>
  </tr>

  <tr>
    <th width="50%">Custom Drone CAD Design</th>
    <th width="50%">F450 Flight Testbed</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/images/drone_cad.png" height="260" alt="Custom CAD"><br>
      <em>Custom 3D airframe modeled in Fusion 360</em>
    </td>
    <td align="center">
      <img src="docs/images/f450_build.jpeg" height="260" alt="F450 Testbed"><br>
      <em>Active F450 test frame with Crossflight FC</em>
    </td>
  </tr>

  <tr>
    <th width="50%">Zero-PCB TX Prototype</th>
    <th width="50%">Mission Planner Calibration</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/images/tx_prototype.jpeg" height="260" alt="Zero PCB TX"><br>
      <em>Working bench prototype with OLED & toggles</em>
    </td>
    <td align="center">
      <img src="docs/images/mission_planner.png" height="260" alt="Mission Planner"><br>
      <em>Sensor, RC, and failsafe verification</em>
    </td>
  </tr>
</table>

## ✅ Phase 1: Completed Subsystems

### 1. Custom 2.4 GHz TX-RX System
- **Transmitter Hardware:** Built around an **ESP32-WROOM-32E** and **nRF24L01+ PA/LNA** (SMA antenna), featuring dual analog joysticks, SPST **ARM** (`SAFE`/`LIVE`) and SPDT **MODE** toggles, a `0.96"` I²C OLED (`0x3C`), 4 status LEDs, and an active buzzer.
- **PCB Design:** 2-layer `1.6 mm` FR4 gamepad PCB (`150 × 112 mm`) designed in **KiCad** with dual-stage power regulation (**LM2596S-5** buck to `5 V` → **AMS1117-3.3** LDO to `3.3 V`), reverse-polarity Schottky protection, resistor-divider battery sensing (`VBAT ÷ 3`), and strict RF antenna copper keep-out zones.
- **Receiver & Link Firmware:** Custom C++ (Arduino/ESP32) firmware transmitting 6 channels (`Roll`, `Pitch`, `Throttle`, `Yaw`, `Arm`, `Mode`). The onboard ESP32 receiver outputs **inverted SBUS** (`172–1811`) over `Serial2` to the flight controller with an automated **1-second packet-loss failsafe**.

### 2. Airframe Engineering (F450 Testbed + Custom CAD)
- **Active Testbed (F450):** Readymade F450 Quad-X frame equipped with `1400KV` BLDC motors, 3S `11.1 V` LiPo power distribution, and vibration-isolated flight controller mounting for safe bench calibration and flight validation.
- **Custom 3D CAD Airframe:** Designed in **Fusion 360** to accommodate the custom electronics stack, battery bay, and future companion-computer/sensor payload mounts.

### 3. Flight Controller & Mission Planner Configuration
- **Controller:** **Radiolink Crossflight** running **ArduCopter** (`Quad-X`).
- **Calibration & Tuning:** Completed accelerometer, internal compass, radio (`RC3`/`RC4` trim & `RC4_DZ = 100`), and ESC calibrations.
- **Flight Modes & Safety:** Configured non-GPS flight modes (**Stabilize** and **AltHold** on `CH6`), dedicated hardware arming (`RC5_OPTION = 153`), 3S low-battery failsafe (`10.5 V` → Land), and radio link-loss failsafe.

<details>
<summary><b>📋 Click to expand: RC Channel Mapping & Key Parameters</b></summary>

| Channel | Function | Control | ArduPilot Parameter |
| :---: | :--- | :--- | :--- |
| **CH1** | Roll | Right Stick X | Standard |
| **CH2** | Pitch | Right Stick Y | Standard |
| **CH3** | Throttle | Left Stick Y | `RC3_REVERSED = 1` |
| **CH4** | Yaw | Left Stick X | `RC4_REVERSED = 1`, `RC4_DZ = 100` |
| **CH5** | Arm / Disarm | Right Toggle (`SAFE`/`LIVE`) | `RC5_OPTION = 153` |
| **CH6** | Flight Mode | Left Toggle (`MOD 1/2`) | `FLTMODE_CH = 6` (`Stabilize` / `AltHold`) |

</details>

---

## 🧠 Phase 2: Autonomous Navigation with ROS 2 *(In Progress)*

The next phase of this repository focuses on bridging the validated flight hardware with an onboard autonomy stack:

- **Companion Computer Integration:** Connecting an onboard Linux companion computer (**Raspberry Pi 4B**) to the Crossflight via **MAVLink** over UART.
- **ROS 2 Middleware:** Implementing **ROS 2** nodes and **MAVROS** for offboard control, state estimation, and programmatic waypoint execution.
- **Simulation-First Validation:** Testing autonomous navigation, obstacle avoidance, and mission logic in **Gazebo SITL** before deploying to the physical airframe.
- **Navigation & Telemetry:** Integrating the **NEO-6M GPS** directly into the Crossflight UART for outdoor `Loiter` / `RTL` / `Auto` modes, alongside bi-directional telemetry.

---

## 📂 Repository Structure

```text
.
├── hardware/
│   ├── tx_pcb/                 # KiCad 2-layer gamepad TX PCB documentation & renders
│   └── rx_wiring/              # ESP32 SBUS receiver schematics & pinouts
├── cad/
│   └── custom_drone_frame/     # Custom 3D airframe renders & assembly visuals (Fusion 360)
├── firmware/
│   ├── esp32_tx/               # Transmitter firmware (nRF24L01+, ADC1, OLED)
│   └── esp32_rx_sbus/          # Receiver firmware (nRF24L01+ -> Inverted SBUS + Failsafe)
├── config/
│   └── crossflight_f450.param  # Exported Mission Planner / ArduCopter parameter file
├── autonomy_ros2/              # [WIP] ROS 2 packages, MAVROS launch files & SITL configs
├── docs/
│   └── images/                 # Hardware photos, PCB renders, and calibration screenshots
└── README.md
```

---

## ⚠️ Safety Protocol

> [!CAUTION]
> Always **remove all propellers** during bench testing, firmware flashing, and Mission Planner calibration.

- **Power Sequence:** Power ON the **transmitter first**, then connect the drone's 3S LiPo battery. Disconnect the **drone battery first**, then power OFF the transmitter.
- **Pre-Arm Verification:** Confirm the **ARM** toggle is in `SAFE`, **MODE** is set to `Stabilize`, and Throttle is at minimum before powering the aircraft.

---

## 🗺️ Project Roadmap

- [x] Custom 2.4 GHz TX-RX Zero-PCB prototype & SBUS receiver firmware
- [x] 2-layer KiCad gamepad TX PCB schematic & DRC-clean layout
- [x] Custom 3D drone airframe CAD design (Fusion 360)
- [x] F450 testbed assembly & ArduCopter Mission Planner calibration
- [ ] Fabricate & assemble final 2-layer TX PCB
- [ ] Direct NEO-6M GPS integration on Crossflight for outdoor `Loiter` / `RTL`
- [ ] **ROS 2 + MAVROS** companion computer integration & Gazebo SITL validation
- [ ] Autonomous waypoint & mission execution on the physical airframe

---

## 📄 License

**Copyright © 2026 Hazijul Haque. All Rights Reserved.**

This repository is published for portfolio inspection and technical documentation purposes only. Editable CAD, schematic, and PCB source files are withheld, and no part of this hardware design, CAD model, or firmware may be copied, redistributed, or used commercially without explicit written permission from the author.

---

## 👤 Author

**Hazijul Haque**  
GitHub: [@Hazijul-rbot](https://github.com/Hazijul-rbot) 
B.Tech Electronics & Communication Engineering (AI & Cybernetics) — VIT Bhopal
