# Minkowski Fractal Patch Antenna

### Compact X-Band (9.8 GHz) Microstrip Patch Antenna Design & Simulation

![CST Studio](https://img.shields.io/badge/CST_Studio_Suite-Learning_Edition-005386?style=flat)
![Frequency](https://img.shields.io/badge/Frequency-9.8_GHz_(X--Band)-008080?style=flat)
![Substrate](https://img.shields.io/badge/Substrate-Rogers_RT%2Fduroid_5880-007ACC?style=flat)
![S11](https://img.shields.io/badge/S11--15.92_dB-2EA44F?style=flat)
![VSWR](https://img.shields.io/badge/VSWR-1.38-2EA44F?style=flat)
![License](https://img.shields.io/badge/License-MIT-E5B80B?style=flat)

---

## Introduction

**Minkowski Fractal Patch Antenna** is a compact, inset-fed microstrip patch antenna designed and simulated at **9.8 GHz (X-band)** using **CST Studio Suite Learning Edition**. Built on a low-loss **Rogers RT/duroid 5880** substrate ($\varepsilon_r = 2.2$, $h = 0.787$ mm, $\tan\delta = 0.0009$), it uses 1st-iteration Minkowski fractal notches on three edges to lengthen the surface current path and achieve miniaturization without sacrificing impedance matching or radiation efficiency.

Developed as a team project for **EC23501 – Antenna and Wave Propagation** (Semester 05, Batch 2024–2028), Department of Electronics Engineering, Madras Institute of Technology, Anna University, Chennai.

---

## Objective
- **Resonant Frequency:** 9.8 GHz (X-band)
- **Return Loss ($S_{11}$):** $\le -15$ dB
- **VSWR:** $< 1.5$
- **Directivity:** 6–8 dBi (broadside radiation)
- **Total Efficiency:** $> 80\%$

---

## Antenna Design Parameters
| Parameter | Symbol | Value |
| :--- | :---: | :---: |
| Operating Frequency | $f_0$ | 9.8 GHz |
| Substrate Material | — | Rogers RT/duroid 5880 |
| Relative Permittivity | $\varepsilon_r$ | 2.2 |
| Loss Tangent | $\tan\delta$ | 0.0009 |
| Substrate Thickness | $h$ | 0.787 mm (31 mil) |
| Copper Thickness | $t$ | 0.035 mm (1 oz) |
| Board Size | $G_s \times G_s$ | 25 × 25 mm |
| Patch Width | $W$ | 12.1 mm |
| Initial Patch Length | $L_{\text{init}}$ | 9.87 mm |
| Tuned Patch Length | $L$ | 9.47 mm |
| 50 Ω Feed Line Width | $W_f$ | 2.4 mm |
| Feed Line Length | $L_f$ | 7.765 mm |
| Inset Depth / Gap | $y_0$ / $g$ | 3.0 mm / 0.5 mm |
| Fractal Notch Depth | $d$ | 1.0 mm |
| Top Notch Width | $N_{w1}$ | 4.033 mm ($W/3$) |
| Side Notch Width | $N_{w2}$ | 3.157 mm ($L/3$) |

---

## Simulation Results (at 9.8 GHz)
| Metric | Simulated Value | Target | Status |
| :--- | :---: | :---: | :---: |
| Return Loss ($S_{11}$) | **-15.92 dB** | $\le -15$ dB | Pass |
| VSWR | **1.38** | $< 1.5$ | Pass |
| Directivity (3D) | **8.182 dBi** | 6–8 dBi | Pass |
| Main Lobe Magnitude (Polar, $\phi = 90^\circ$) | **8.19 dBi** (at $2.0^\circ$) | 6–8 dBi | Pass |
| Radiation Efficiency | **-0.6209 dB** (~86.7%) | $> 80\%$ | Pass |
| Total Efficiency | **-0.7334 dB** (~84.5%) | $> 80\%$ | Pass |
| -10 dB Impedance Bandwidth | **~225 MHz** (9.68–9.91 GHz) | — | — |
| 3 dB Angular Beamwidth | **73.5°** | — | — |
| Side Lobe Level | **-15.6 dB** | — | — |

---

## Key Engineering Takeaway
Etching 1st-iteration Minkowski fractal notches on the top, left, and right edges of the patch lengthens the surface current path, compacting the antenna and shifting the resonant frequency downward. Parametrically tuning the physical patch length from **9.87 mm to 9.47 mm** compensated for this shift and centered resonance cleanly at **9.8 GHz**.

---

## Results & Visualizations
### 1. 3D Antenna Geometry
![Antenna Geometry](images/01_antenna_geometry.png)

### 2. Return Loss ($S_{11}$)
![S11 Plot](images/02_s11_return_loss.png)

### 3. Voltage Standing Wave Ratio (VSWR)
![VSWR Plot](images/03_vswr.png)

### 4. 3D Far-Field Directivity
![3D Far-Field](images/04_3d_farfield.png)

### 5. Polar Radiation Pattern ($\phi = 90^\circ$)
![Polar Radiation Pattern](images/05_polar_radiation_pattern.png)

---

## Repository Structure
```text
minkowski-fractal-patch-antenna-9.8ghz/
├── README.md
├── report/
│   └── Minkowski_Fractal_Antenna_Report.pdf
├── images/
│   ├── 01_antenna_geometry.png
│   ├── 02_s11_return_loss.png
│   ├── 03_vswr.png
│   ├── 04_3d_farfield.png
│   └── 05_polar_radiation_pattern.png
└── cst-model/
    └── antenna_9.8ghz.zip   # Optional lightweight CST model archive
