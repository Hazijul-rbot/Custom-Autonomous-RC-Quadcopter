<div align="center">

# 📡 ESP32 2.4 GHz Drone Transmitter (TX)

**A custom gamepad-style RC transmitter built around an ESP32-WROOM-32E, nRF24L01+ PA/LNA radio, 0.96" OLED display, and dual analog joysticks — designed for ArduPilot flight controllers.**

[![MCU](https://img.shields.io/badge/MCU-ESP32--WROOM--32E-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](#hardware)
[![RF](https://img.shields.io/badge/RF-nRF24L01%2B%20PA%2FLNA%202.4GHz-007ACC?style=for-the-badge)](#system-architecture)
[![EDA](https://img.shields.io/badge/PCB-KiCad%202--Layer-314CB0?style=for-the-badge&logo=kicad&logoColor=white)](#pcb-specifications)
[![Protocol](https://img.shields.io/badge/FC%20Link-SBUS%20%7C%20ArduPilot-F59E0B?style=for-the-badge)](#control-chain--flight-integration)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-111827?style=for-the-badge)](#license)

[Gallery](#-gallery) • [Features](#-key-features) • [Architecture](#-system-architecture) • [Hardware](#-hardware) • [Control Chain](#-control-chain--flight-integration) • [Safety](#-safety-protocol) • [Roadmap](#-roadmap)

</div>

---

> [!NOTE]
> **Project Status:** Zero-PCB prototype assembled, firmware flashed, and bench-calibrated with a **Radiolink Crossflight** (ArduCopter) via SBUS. Custom 2-layer gamepad PCB layout is complete, DRC-clean, and ready for fabrication.

---

## 📸 Gallery

> Replace the placeholder images in `docs/images/` with your own renders and build photos.

| PCB Layout (Top) | Schematic Overview |
| :---: | :---: |
| <img src="images/pcb_top.png" width="400" alt="PCB Top"> | <img src="images/schematic.png" width="400" alt="Schematic"> |
| *2-layer 150 × 112 mm gamepad layout* | *Power, MCU, RF, and I/O schematic* |

| 3D Render (Front) | 3D Render (Back) |
| :---: | :---: |
| <img src="images/3d_front.png" width="400" alt="3D Front"> | <img src="images/3d_back.png" width="400" alt="3D Back"> |
| *Ergonomic controller form factor* | *Ground plane & routing view* |

| Assembled Prototype | Bench & Flight Testing |
| :---: | :---: |
| <img src="images/assembled.jpg" width="400" alt="Assembled"> | <img src="images/in_use.jpg" width="400" alt="In Use"> |
| *Hardware prototype* | *Mission Planner calibration & live link* |


---

## ✨ Key Features

- **Dual-Core Control:** Powered by an **ESP32-WROOM-32E** using dedicated `ADC1` channels for jitter-free stick sampling.
- **Long-Range 2.4 GHz Link:** **nRF24L01+ PA/LNA** with an SMA external antenna, positioned at the top-right board edge with a strict copper keep-out zone.
- **Ergonomic Gamepad Layout:** Custom 2-layer FR4 PCB (`150 × 112 mm`) with dual 2-axis analog joysticks, **ARM** toggle (SPST), and **MODE** toggle (SPDT).
- **Live Telemetry & Feedback:** **0.96" I²C OLED** (SSD1306), 4 dedicated status LEDs (`ARM`, `MODE`, `LINK`, `PWR`), and an active buzzer for arming/failsafe alerts.
- **Robust Dual-Stage Power:** 2S LiPo (`7.4 V`) input with reverse-polarity Schottky protection, **LM2596S-5** buck converter (`5 V`), **AMS1117-3.3** LDO (`3.3 V`), and onboard resistor-divider battery voltage sensing.
- **Serviceability:** Dedicated `BOOT` / `RESET` pushbuttons, exposed 4-pin UART programming header, and 4 corner mounting holes for a 3D-printed enclosure.

---

## 🧭 System Architecture

```mermaid
flowchart LR
    BAT["🔋 2S LiPo (7.4 V)"] --> SW["Power Switch + Schottky (D6)"]
    SW --> BUCK["LM2596S-5 Buck (5 V)"]
    BUCK --> LDO["AMS1117-3.3 LDO (3.3 V)"]

    LDO --> ESP["ESP32-WROOM-32E"]
    LDO --> NRF["nRF24L01+ PA/LNA"]
    LDO --> OLED["0.96&quot; I²C OLED"]
    LDO --> JOY["Dual Joysticks (4-Axis)"]

    JOY -- "4x ADC1" --> ESP
    SWS["ARM + MODE Switches"] -- "GPIO" --> ESP
    BAT -- "20kΩ / 10kΩ Divider" --> ESP
    ESP -- "SPI" --> NRF
    ESP -- "I²C" --> OLED
    ESP -- "GPIO" --> IND["4x LEDs + Buzzer"]

    NRF -. "2.4 GHz RF" .-> RX["ESP32 Receiver"]
    RX -- "Inverted SBUS" --> FC["Radiolink Crossflight (ArduPilot)"]
```

---

## 🛠️ Hardware

### Power Architecture
- **Input:** 2S `7.4 V` LiPo via **J4** (JST), routed through main power switch **SW5** and reverse-polarity Schottky diode **D6**.
- **5 V Rail:** **LM2596S-5** buck converter with `33 µH` inductor (**L1**), `SS34` catch diode (**D3**), and `220 µF` output capacitor.
- **3.3 V Rail:** **AMS1117-3.3** LDO supplying clean `3.3 V` to the ESP32, nRF24L01+, OLED, and joysticks.
- **Battery Sensing:** `20 kΩ / 10 kΩ` resistor divider (`BATT_SENSE = VBAT ÷ 3`) connected to `IO36` (`SENSOR_VP`), safely supporting up to 3S LiPo packs within the ESP32 ADC range.

### PCB Specifications
| Parameter | Specification |
| :--- | :--- |
| **Layers / Substrate** | 2-layer, `1.6 mm` FR4, HASL or ENIG |
| **Dimensions** | `~150 × 112 mm` (gamepad outline, 4 mounting holes) |
| **Copper Pour** | Full `GND` pour on Top & Bottom layers |
| **Trace Widths** | `0.25 mm` signal · `0.4 mm` 3.3 V · `0.8 mm` VBAT / 5 V / switch node |
| **Minimum Clearance** | `0.25 mm` |
| **RF Keep-Out** | Zero copper under ESP32 & nRF24 antennas; nRF24 overhangs top-right corner |

<details>
<summary><b>📋 Click to expand: Main Bill of Materials (BOM)</b></summary>

| Ref | Component | Function |
| :--- | :--- | :--- |
| `U2` | ESP32-WROOM-32E | Main microcontroller |
| `U1` | nRF24L01+ PA/LNA (SMA) | 2.4 GHz radio transceiver |
| `U3` | 0.96" I²C OLED (4-pin, `0x3C`) | Status & telemetry display |
| `U4` | LM2596S-5 | Step-down buck converter (`VBAT → 5 V`) |
| `U5` | AMS1117-3.3 | Linear regulator (`5 V → 3.3 V`) |
| `L1` / `D3` | `33 µH` / `SS34` | Buck inductor & Schottky catch diode |
| `D6` | Schottky diode (SMA) | Reverse-polarity protection |
| `SW5` | SPST toggle | Main power switch |
| `SW4` | SPST toggle | **ARM** switch (`SAFE` / `LIVE`) |
| `SW3` | SPDT toggle (center-off) | **MODE** switch |
| `SW1` / `SW2` | Tactile pushbuttons | `RESET (EN)` / `BOOT (IO0)` |
| `J3` / `J9` | 5-pin headers | Left & right 2-axis joysticks |
| `J1` | 4-pin header | UART programming (`3V3`, `GND`, `TX`, `RX`) |
| `J2` | 2-pin header | Active buzzer |
| `J4` | 2-pin JST | 2S LiPo battery input |
| `D1, D2, D4, D5` | 3 mm LEDs | `ARM`, `MODE`, `LINK`, `Power` indicators |

</details>

<details>
<summary><b>🔌 Click to expand: ESP32 Pinout Map</b></summary>

| GPIO | Net / Signal | Peripheral |
| :--- | :--- | :--- |
| `IO32` | `JOY1_X` | Left stick X — Yaw (`ADC1`) |
| `IO33` | `JOY1_Y` | Left stick Y — Throttle (`ADC1`) |
| `IO34` | `JOY2_X` | Right stick X — Roll (`ADC1`, input-only) |
| `IO35` | `JOY2_Y` | Right stick Y — Pitch (`ADC1`, input-only) |
| `IO36` | `BATT_SENSE` | Battery voltage divider (`20 kΩ / 10 kΩ`) |
| `IO16` | `SW_ARM` | Arm switch (active-low to `GND`) |
| `IO17` | `SW_MODE_1` | Mode switch, position 1 |
| `IO14` | `SW_MODE_2` | Mode switch, position 2 |
| `IO25` | `LED_ARM` | ARM status LED |
| `IO26` | `LED_MODE` | MODE status LED |
| `IO27` | `LED_LINK` | RF link status LED |
| `IO13` | `BUZZER` | Audible alert buzzer |
| `IO18` | `NRF_SCK` | nRF24 SPI Clock |
| `IO19` | `NRF_MISO` | nRF24 SPI MISO |
| `IO23` | `NRF_MOSI` | nRF24 SPI MOSI |
| `IO5` | `NRF_CSN` | nRF24 SPI Chip Select |
| `IO4` | `NRF_CE` | nRF24 Chip Enable |
| `IO21` | `OLED_SDA` | OLED I²C Data |
| `IO22` | `OLED_SCL` | OLED I²C Clock |
| `IO1` / `IO3` | `UART_TX` / `UART_RX` | Programming header `J1` |
| `IO0` / `EN` | `BOOT` / `RESET` | Flash mode & RC reset (`10 kΩ / 1 µF`) |

*Unconnected pins:* `IO12`, `IO15`, `IO2`, and nRF24 `IRQ`.

</details>

---

## 🎮 Control Chain & Flight Integration

### 1. Signal Pipeline
1. **Sampling & Scaling:** The ESP32 samples all 4 joystick axes via `ADC1`, applies deadzone filtering, and maps each channel to `1000–2000 µs`.
2. **RF Transmission:** Channel data is packed into a compact binary struct and transmitted over **2.4 GHz** via the **nRF24L01+ PA/LNA**.
3. **SBUS Output:** On the drone, an ESP32 receiver decodes the payload and outputs **inverted SBUS** (`172–1811`) on `Serial2` to the **Radiolink Crossflight** running **ArduCopter**, with a **1-second packet-loss failsafe**.

### 2. Channel Mapping
| Channel | Function | Physical Control | ArduPilot Parameter |
| :---: | :--- | :--- | :--- |
| **CH1** | Roll | Right Stick X | Standard |
| **CH2** | Pitch | Right Stick Y | Standard |
| **CH3** | Throttle | Left Stick Y | Standard |
| **CH4** | Yaw | Left Stick X | `RC4_DZ = 100` |
| **CH5** | Arm / Disarm | Right Toggle (`SW4`: SAFE / LIVE) | `RC5_OPTION = 153` |
| **CH6** | Flight Mode | Left Toggle (`SW3`: Stabilize / AltHold) | `FLTMODE_CH = 6` |

### 3. RF Packet Structure
```c
typedef struct __attribute__((packed)) {
    uint16_t throttle;  // 1000..2000
    uint16_t yaw;       // 1000..2000
    uint16_t pitch;     // 1000..2000
    uint16_t roll;      // 1000..2000
    uint8_t  arm;       // 0 = SAFE (Disarmed), 1 = LIVE (Armed)
    uint8_t  mode;      // 0 = Stabilize, 1 = AltHold
} TxPacket;
```

### 4. Onboard Indicators
| Indicator | Function |
| :--- | :--- |
| **Power LED** | Confirms 3.3 V / 5 V power rail is active |
| **ARM LED** | Mirrors `SW4` (`SAFE` / `LIVE`) arming state |
| **MODE LED** | Indicates active flight mode (`Stabilize` / `AltHold`) |
| **LINK LED** | Active RF telemetry / link acknowledgement |
| **Buzzer** | Low-battery warning, arming tone, and link-loss alert |
| **0.96" OLED** | Real-time display of arming state, flight mode, battery voltage, and channel values |

---

## ⚠️ Safety Protocol

> [!CAUTION]
> Always **remove all propellers** during bench testing, Mission Planner calibration, and firmware updates.

- **Power Sequence:** Always power ON the **transmitter first**, then plug in the drone's LiPo battery. Power OFF the **drone first**, then the transmitter.
- **Arming Check:** Confirm the **ARM** toggle is in `SAFE` and Throttle is at minimum before connecting the flight battery.
- **Failsafe Verification:** Verify that turning off the transmitter triggers the receiver's 1-second failsafe (motors stop / land) with propellers removed before every flight.

---

## 💻 Flashing & Hardware Notes

> [!IMPORTANT]
> If working with the PCB project locally, **do not** run *Update Footprints from Library* in KiCad. The ESP32 (`GND` pads 1, 15, 38, 39) and 0.96" OLED (`27.3 × 27.8 mm`, `GND-VCC-SCL-SDA`) footprints are customized.

- **Flashing the ESP32:** Connect a `3.3 V` USB-UART adapter to **J1** (`3V3`, `GND`, `TX`, `RX`). Hold **BOOT**, tap **RESET**, release **BOOT**, and upload via Arduino IDE or ESP-IDF.
- **DRC Notes:** Custom footprint warnings (`lib_footprint_mismatch`, `lib_footprint_issues`) are expected and safe to set to *Ignore* in KiCad's Board Setup.

---

## 🗺️ Roadmap

- [x] 2-layer gamepad PCB schematic & routed layout
- [x] Zero-PCB hardware prototype & nRF24L01+ SBUS link
- [x] Radiolink Crossflight (ArduPilot) calibration & bench failsafe testing
- [ ] Fabricate & assemble final 2-layer KiCad PCB
- [ ] Bi-directional RF24 Ack-Payload telemetry (drone battery & RSSI on OLED)
- [ ] 3D-printed ergonomic enclosure (Fusion 360)
- [ ] Outdoor range & flight test logs

---

## 📄 License

**Copyright © 2026 Hazijul Haque. All Rights Reserved.**

This repository is published for documentation and portfolio inspection purposes only. Editable CAD, schematic, and PCB source files are withheld, and no part of this hardware design or firmware may be copied, redistributed, or used commercially without explicit written permission from the author.

---

## 👤 Author

**Hazijul Haque**  
B.Tech Electronics & Communication Engineering (AI & Cybernetics) — VIT Bhopal  
Head of Electronics, Vidrut Drones | Avionics Team, Team Agnipaksha
