# SoilSage: AI-Driven Precision Soil Sustainability

**Course:** ECS2001 — Project Ideation, Design and Prototyping  
**Created by:** Rahul, Abhiram, Nikhil, Sanjeev, Saketh and Shyam  

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![ESP32 38-Pin](https://img.shields.io/badge/Hardware-ESP32%2038--Pin%20NodeMCU-red.svg)](docs/setup.md)
[![Model Accuracy](https://img.shields.io/badge/EBM%20Accuracy-99.55%25-brightgreen.svg)](ml/model/soil_model.pkl)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Hardware Architecture & Setup](#hardware-architecture--setup)
- [The 3-Pillar Console & UI Design](#the-3-pillar-console--ui-design)
- [Project Structure](#project-structure)
- [Installation & Quickstart](#installation--quickstart)
- [Running the Application](#running-the-application)
  - [🌐 Web Dashboard Console](#-web-dashboard-console)
  - [🧪 Interactive 3-Soil Sample Demo Tool](#-interactive-3-soil-sample-demo-tool)
  - [💻 Standalone Terminal CLI Scripts](#-standalone-terminal-cli-scripts)
- [Command Line Flags & Options](#command-line-flags--options)
- [Explainable AI Model (EBM)](#explainable-ai-model-ebm)
- [Troubleshooting & FAQ](#troubleshooting--faq)
- [Team & Contributions](#team--contributions)

---

## Overview

**SoilSage** is a precision agriculture cyber-physical system designed to combat soil acidification, nutrient depletion, and chemical fertilizer overuse. By integrating real-time IoT hardware telemetry with an **Agronomic Explainable Boosting Machine (EBM)**, SoilSage measures field chemistry, diagnoses macro-nutrient imbalances, recommends the optimal crop from 22 agricultural cultivars, and formulates precise chemical/organic soil amendment plans.

![SoilSage Hardware Prototype & Live Dashboard](previews/Project_img.jpeg)
*SoilSage bench prototype: 38-pin ESP32 rig with mounted pH electrode, soil slurry samples, and live Mint Greenhouse web console.*

---

## Key Features

- **38-Pin ESP32 Sensor Array:** Acquires live Soil pH, Nitrogen (N), Phosphorus (P), Potassium (K), Soil Solution Temperature (DS18B20), Ambient Air Temperature, and Humidity (DHT11).
- **Fail-Safe Zero NPK / Uninserted Probe UX:** When the sensor is in the air or soil is uninserted (`0, 0, 0 mg/kg`), the system suppresses default crop predictions and prompts *"Please insert soil sample"* on both the Web Console and the 16×2 LCD screen without greying out the tiles.
- **Persistent 16×2 LCD Dual-Readout:** Displays live sensor readings (`pH:6.5 T:30.5C` / `N:0 P:0 K:0`) on Line 0 while simultaneously keeping `Insert Soil Smpl` on Line 1.
- **Dual-Slope Calibrated pH Compensation:** Calibrated with SDFCL pH 4.0, 7.0, and 9.2 analytical buffers (`PH_VOLTAGE_PH7 = 1.114V`, `PH_SLOPE_ACID = 0.1805`, `PH_SLOPE_ALKALINE = 0.1438`) dynamically compensated by live DS18B20 water temperature.
- **Frame-Hunting Modbus RTU Engine:** Resilient RS485 communication searching for the `0x01 0x03 0x06` frame sync header across a 32-byte circular buffer, eliminating MAX485 `DE/RE` line transient glitch bytes.
- **Explainable Boosting Machine (`AgronomicEBMClassifier`):** 99.55% validation accuracy across 22 crops, providing exact biological window evaluations and plain-language reasoning.
- **Interactive 3-Sample Demo Suite:** Dedicated terminal and web demonstration workflows for testing and comparing 3 distinct soil samples side-by-side.
- **Mint Greenhouse Visual Console:** Built strictly on the `Design.md` design system (`#b7ffb4` Mint canvas, `#262626` Carbon Ink borders, `#00ff00` Lime botanical specimen accents, JetBrains Mono metrics).

---

## Hardware Architecture & Setup

> [!IMPORTANT]
> **Hardware Specification:**  
> This system is built specifically for the **38-Pin ESP32 NodeMCU (DevKitC V4 / NodeMCU-32S)**.  
> **Do NOT use the 30-Pin DevKit V1** — pinout locations and header assignments differ.

The hardware node integrates five peripherals onto a single **38-Pin ESP32 NodeMCU-32S** using a **star ground layout** (isolating the sensitive analog pH return path from digital and 12V loads):

- **NPK Soil Sensor (RS485 Modbus RTU, 12V DC)** via a **MAX485** transceiver (`RX2`/GPIO 16, `TX2`/GPIO 17, `D4`/GPIO 4)
- **Analog pH Probe (PH-4502C)** on `D34` (GPIO 34) through a 10kΩ series protection resistor, with a dedicated analog `GND` pin
- **DS18B20 Waterproof Temp Probe** on `D5` (GPIO 5) with a 4.7kΩ pull-up resistor to `3V3`
- **DHT11 Air Temp & Humidity Sensor** on `D18` (GPIO 18)
- **16×2 I2C LCD Display (`0x27`)** on `D21` (SDA) and `D22` (SCL)

![SoilSage 38-Pin ESP32 Circuit & Wiring Schematic](previews/Project_img.png)

### Detailed Hardware Documentation

| Document | Contents |
| --- | --- |
| [`docs/wiring.md`](docs/wiring.md) | 38-pin top-view board pin map, breadboard power rails, star grounding layout, per-module ASCII schematics, and connection table |
| [`docs/setup.md`](docs/setup.md) | Top & bottom silkscreen views, 12V common-ground architecture, dual-slope Nernst pH calibration, slurry prep, and fail-safe display protocols |
| [`docs/component_list.md`](docs/component_list.md) | Full Bill of Materials (BOM), estimated costs, and sourcing/compatibility notes |

---

## The 3-Pillar Console & UI Design

The web interface (`app/templates/dashboard.html`) is structured into 3 distinct functional pillars:

```text
 ┌─────────────────────────────────────────────────────────────────────────────┐
 │ ◉ 01 / RECOMMENDED CROP                                                     │
 │ PRIMARY CULTIVAR SPECIMEN                                                   │
 │ Rice                                      [ 98.4% match ]                   │
 │ Runner-ups: Jute (1.4%) · Maize (0.2%)                                      │
 ├─────────────────────────────────────────────────────────────────────────────┤
 │ ◉ 02 / FERTILIZER MIX                                                       │
 │ [ Urea + DAP ]  [ Agricultural Lime ]                                       │
 │ Dosage: Urea ≈55 kg/ha · DAP ≈60 kg/ha · Lime ≈400 kg/ha                    │
 ├─────────────────────────────────────────────────────────────────────────────┤
 │ ◉ 03 / WHY RICE FITS YOUR SOIL                                              │
 │ [ 92% soil match ]                                                          │
 │ • Humidity: 82.0% (Ideal match)  • Soil pH: 6.50 (Ideal match)              │
 │ • Nitrogen: 90 mg/kg (Good fit)  • Phosphorus: 42 mg/kg (Good fit)          │
 └─────────────────────────────────────────────────────────────────────────────┘
```

---

## Project Structure

```text
├── app/
│   ├── app.py                     # Flask web server, serial/Wi-Fi telemetry & ML API
│   ├── templates/
│   │   └── dashboard.html         # Mint Greenhouse 3-pillar console template
│   └── static/
│       ├── css/soilsage.css       # Complete botanical design styling
│       ├── js/dashboard.js        # Live polling (2s), Chart.js & UI update engine
│       └── vendor/                # Offline Tabler & Chart.js dependencies
├── ml/
│   ├── ebm_model.py               # AgronomicEBMClassifier architecture & agronomy knowledge base
│   ├── dataset/
│   │   └── Crop_recommendation.csv # 22-crop multi-nutrient agricultural dataset
│   ├── model/
│   │   └── soil_model.pkl         # Serialized EBM model (pickle protocol 4)
│   └── training/
│       ├── train_ebm.py           # Standalone training script
│       └── train.ipynb            # Jupyter evaluation notebook
├── scripts/
│   ├── demo_samples.py            # Interactive 3-soil sample evaluation & matrix tool
│   ├── ser_script.py              # Standalone CLI bridge for USB serial hardware
│   └── sim_script.py              # Standalone simulation CLI demo
├── esp32/
│   ├── esp32_full_serial/         # USB Serial firmware (38-Pin ESP32 + LCD)
│   ├── esp32_full/                # Wi-Fi HTTP POST firmware (38-Pin ESP32 + LCD)
│   └── esp32_test/                # Standalone diagnostic sketches (read_npk, test_ph)
├── docs/
│   ├── setup.md                   # Complete 38-Pin ESP32 wiring & calibration guide
│   ├── wiring.md                  # Detailed pinout & star grounding guide
│   └── component_list.md          # Bill of materials and hardware specifications
├── README.md                      # Primary project documentation
└── repo.zip                       # Synchronized repository archive
```

---

## Installation & Quickstart

### 1. Clone or Extract the Repository

```bash
git clone https://github.com/nanoraptor/SoilSage.git
cd SoilSage
```

### 2. Install Python Dependencies

```bash
python3 -m pip install pandas joblib pyserial scikit-learn flask
```

### 3. Flash the 38-Pin ESP32 Firmware

1. Open [`esp32/esp32_full_serial/esp32_full_serial.ino`](esp32/esp32_full_serial/esp32_full_serial.ino) in Arduino IDE.
2. Select **Board:** `ESP32 Dev Module` and your serial port (`/dev/ttyUSB0` or `COM3`).
3. Click **Upload** ($\rightarrow$).
4. Close the Arduino IDE Serial Monitor before starting the Python server.

---

## Running the Application

### 🌐 Web Dashboard Console

```bash
# Recommended: USB Serial connection to ESP32
python3 app/app.py --serial

# Simulation Mode (Software demonstration without hardware)
python3 app/app.py --sim

# Wi-Fi Mode (Receives HTTP POST payloads from ESP32)
python3 app/app.py --esp32
```

Open **`http://127.0.0.1:5000`** in your browser.  
*(Press `Ctrl + Shift + R` for a clean cache reload).*

---

### 🧪 Interactive 3-Soil Sample Demo Tool

Designed specifically for project evaluations, viva presentations, and comparing 3 distinct soil samples:

```bash
# Option A: Run simulated dry-run rehearsal with 3 agronomic archetypes
python3 scripts/demo_samples.py --simulate

# Option B: Live capture with connected 38-Pin ESP32
python3 scripts/demo_samples.py --serial

# Option C: Interactive menu (evaluate samples 1, 2, 3 individually and compare)
python3 scripts/demo_samples.py
```

The tool records readings for Sample 1, Sample 2, and Sample 3 and generates a side-by-side **Comparative Agronomic Matrix**:

```text
╔══════════════════════════════════════════════════════════════════════════════════════════╗
║                     SOILSAGE 3-SAMPLE COMPARATIVE AGRONOMIC MATRIX                       ║
╠════════════════════════════╦═════════════════════╦═════════════════════╦═════════════════════╣
║ Parameter                  ║ Sample 1            ║ Sample 2            ║ Sample 3            ║
╠════════════════════════════╬═════════════════════╬═════════════════════╬═════════════════════╣
║ Soil pH                    ║ 6.5                 ║ 6.8                 ║ 5.2                 ║
║ Nitrogen (N)               ║ 90.0 mg/kg          ║ 22.0 mg/kg          ║ 40.0 mg/kg          ║
║ Phosphorus (P)             ║ 42.0 mg/kg          ║ 60.0 mg/kg          ║ 65.0 mg/kg          ║
║ Potassium (K)              ║ 43.0 mg/kg          ║ 20.0 mg/kg          ║ 145.0 mg/kg         ║
║ Temperature                ║ 26.5°C              ║ 31.0°C              ║ 28.0°C              ║
╟────────────────────────────╫─────────────────────╫─────────────────────╫─────────────────────╢
║ Recommended Crop           ║ Jute                ║ Mothbeans           ║ Apple               ║
║ AI Match Score             ║ 92.6%               ║ 94.1%               ║ 99.9%               ║
╟────────────────────────────╫─────────────────────╫─────────────────────╫─────────────────────╢
║ pH Remedy                  ║ Balanced            ║ Balanced            ║ Lime (CaCO3)        ║
║ Primary Fertilizer         ║ NPK 19-19-19        ║ NPK 19-19-19        ║ NPK 12-12-17        ║
╚════════════════════════════╩═════════════════════╩═════════════════════╩═════════════════════╝
```

---

### 💻 Standalone Terminal CLI Scripts

```bash
# Direct terminal execution without launching the browser
python3 scripts/ser_script.py --port=/dev/ttyUSB0
```

---

## Command Line Flags & Options

### Web App (`app/app.py`)

| Flag | Description |
| --- | --- |
| *(no flags)* | Starts in **SIM** (simulation) mode by default. |
| `--sim` | Explicitly starts in **SIM** mode. |
| `--serial` | Starts in **SERIAL** mode and auto-detects active port (`/dev/ttyUSB*`). |
| `--serial <PORT>` | Binds directly to a specific port (e.g. `--serial /dev/ttyUSB0`). |
| `--esp32` | Starts in **Wi-Fi Mode** listening on `0.0.0.0:5000` for ESP32 POST packets. |
| `--lock-mode` | Locks the mode selector dropdown in the browser UI. |
| `--no-check` | Disables strict pH bounds clamping for testing extreme buffers. |

---

## Explainable AI Model (EBM)

Unlike black-box neural networks, SoilSage employs an **Explainable Boosting Machine (EBM)** rooted in Generalized Additive Models with pairwise interactions:

$$g(E[y]) = \beta_0 + \sum_{j=1}^{M} f_j(x_j) + \sum_{i \ne j} f_{ij}(x_i, x_j)$$

- **Validation Accuracy:** **99.55%** on stratified 80/20 train/test evaluation across 2,200 agricultural specimens.
- **Input Dimensions (7):** `Nitrogen`, `phosphorus`, `potassium`, `temperature`, `humidity`, `ph`, `rainfall`.
- **Crops Supported (22):** Rice, Maize, Chickpea, Kidneybeans, Pigeonpeas, Mothbeans, Mungbean, Blackgram, Lentil, Pomegranate, Banana, Mango, Grapes, Watermelon, Muskmelon, Apple, Orange, Papaya, Coconut, Cotton, Jute, Coffee.
- **Model Re-training:**

  ```bash
  python3 ml/training/train_ebm.py
  ```

---

## Troubleshooting & FAQ

#### 1. Why does the dashboard say "ESP32 frozen or disconnected"?

The Arduino IDE Serial Monitor is likely open. In Linux, only one application can access `/dev/ttyUSB0` at a time. Close the Serial Monitor tab in Arduino IDE, then restart `python3 app/app.py --serial`.

#### 2. Why does the dashboard say "NPK Sensor Disconnected"?

1. Check that the external **12V DC power supply ground is connected to the ESP32 GND** (Common Ground).
2. Check MAX485 connections: `RO` $\rightarrow$ `RX2` (GPIO 16), `DI` $\rightarrow$ `TX2` (GPIO 17), `DE/RE` tied together to `D4` (GPIO 4).
3. Verify that the sensor is receiving at least 9V–12V DC power.

#### 3. Why does the screen say "Please insert soil sample"?

When the sensor prongs are dry or in air, conductivity is 0 ($N=0, P=0, K=0$). SoilSage intentionally suppresses default crop predictions. Insert the prongs firmly into a moist soil sample to obtain live agronomic recommendations.

#### 4. Why does the pH reading jump around or drift?

Check the grounding first. The pH module `GND` must be on its own ESP32 GND pin (left header, row 14), separate from the LCD, MAX485, 12V supply, DHT11 and DS18B20 grounds (see [`docs/wiring.md`](docs/wiring.md#2-power-rails-and-grounding) and [`docs/setup.md`](docs/setup.md#3-power-architecture--critical-grounding-rule)). Also keep the pH wires short and away from the RS485 and 12V wiring, and make sure the probe is calibrated with the pH 4.0, 7.0 and 9.2 buffers.

---

## Team & Contributions

### 1) Rahul M — System Architect & Backend Lead
- Architected the end-to-end data flow connecting ESP32 telemetry, our ML engine, and the web dashboard.
- Built the core Python backend and API handling, EBM Inference routing, and live response delivery.
- Led full-system integration and deployment across hardware, machine learning, and frontend layers.

### 2) Shyam — ML Data & Model Training
- Analyzed and preprocessed the agricultural dataset across N, P, K, pH, temperature, and humidity features.
- Trained and benchmarked an Explainable Boosting Machine (EBM) for accurate, glass-box crop classification.
- Validated model performance and packaged the trained artifact for live backend inference.

### 3) Nikhil Batchu ( Xennonite ) — ML Inference, Explainability & Soil Neutralization
- Built the production ML inference module integrating our Explainable Boosting Machine (EBM).
- Surfaced feature-level contribution breakdowns so every crop prediction is transparent and verifiable.
- Engineered the soil neutralization recommendation logic to translate live pH and nutrient deficits into actionable adjustments.

### 4) Saketha Ram — Embedded Systems & Hardware Engineering
- Designed the circuit wiring and assembled the multi-sensor ESP32 prototype (NPK, pH, DS18B20, DHT11, and I2C LCD).
- Wrote and executed standalone bring-up and calibration routines to stabilize raw sensor readings.
- Developed the unified ESP32 firmware to stream structured telemetry over both Wi-Fi and serial pipelines.

### 5) Abhiram — Frontend & Data Visualization
- Designed and built the responsive dashboard using Tabler UI and Chart.js.
- Implemented real-time visual indicators for soil metrics, crop predictions, and neutralization advice.
- Tested light/dark themes, mobile/tablet responsiveness, and print-ready report layouts.

### 6) Sanjeev — Telemetry & Simulation Engineer
- Built the serial telemetry bridge to parse and stream live ESP32 sensor payloads into the backend reliably.
- Developed a software-based hardware simulator to emulate real-time sensor streams for offline backend and ML testing.
- Engineered synthetic and worst-case soil profile generators to stress-test edge cases across the entire pipeline.
