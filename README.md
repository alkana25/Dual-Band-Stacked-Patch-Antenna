# Dual-Band Stacked Patch Antenna Design 

This repository presents the design, simulation, and analysis of a **Dual-Band Stacked Microstrip Patch Antenna** operating at **2.45 GHz** (ISM Band) and **5.2 GHz** (WLAN). The antenna utilizes a stacked configuration to achieve dual-frequency operation with enhanced bandwidth and gain characteristics.

The design is optimized and verified using **CST Studio Suite**, focusing on return loss ($S_{11}$), radiation pattern, and VSWR performance.

## Project Overview
* **Antenna Type:** Stacked Microstrip Patch Antenna (Dual-Band).
* **Operating Frequencies:**
  * **Lower Band:** 2.45 GHz (Wi-Fi / Bluetooth / ISM)
  * **Upper Band:** 5.2 GHz (WLAN / Wi-Fi 5)
* **Design Tool:** CST Studio Suite.
* **Feeding Technique:** Coaxial Probe Feed (or Microstrip Line Feed - check PDF for confirmation).
* **Substrate Material:** FR-4 (implied standard) or Rogers (check PDF for specific $\epsilon_r$).

## Repository Contents

| File | Description |
| :--- | :--- |
| `ANTENNA.pdf` | Technical report detailing the antenna geometry, parameter calculations, and simulation results. |
| `SurveyPaper.pdf` | A literature review on dual-band patch antenna techniques and recent advancements. |

## Design Methodology

### 1. Stacked Geometry
The antenna employs a **multi-layer structure** consisting of:
* **Driven Patch:** The bottom patch fed directly by the source, resonating at the primary frequency.
* **Parasitic Patch:** The top patch, electromagnetically coupled to the driven patch, enabling the secondary resonance frequency.
* **Air Gap / Substrate:** Used between layers to improve bandwidth and gain.

### 2. Design Equations
The dimensions of the patches ($W$, $L$) are calculated based on the resonance frequency ($f_r$) and substrate permittivity ($\epsilon_r$):

$$W = \frac{c}{2f_r \sqrt{\frac{\epsilon_r + 1}{2}}}$$

$$L = L_{eff} - 2\Delta L$$

### 3. Simulation & Optimization
The design was simulated in CST Studio Suite to optimize:
* **Return Loss ($S_{11}$):** Target < -10 dB at both 2.45 GHz and 5.2 GHz.
* **VSWR:** Target < 2.0 for efficient power transmission.
* **Gain:** Enhanced directive gain for both bands.

## Key Results (Expected)

| Parameter | 2.45 GHz Band | 5.2 GHz Band |
| :--- | :--- | :--- |
| **Return Loss ($S_{11}$)** | < -10 dB | < -10 dB |
| **Bandwidth** | ~100 MHz | ~200 MHz |
| **Gain** | > 2 dBi | > 4 dBi |
| **Radiation Pattern** | Broadside Directional | Broadside Directional |

## Applications
This dual-band antenna is suitable for:
* **Wi-Fi Applications** (IEEE 802.11 a/b/g/n/ac)
* **Bluetooth & Zigbee**
* **IoT Devices** requiring multi-standard connectivity.

---
*This project was developed as part of the Antenna Design course curriculum.*
