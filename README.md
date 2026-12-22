# Néstor O. Vásquez C.

**Electronic Engineer · MSc Data Analytics**
Machine learning on embedded hardware, from the sensor to the arithmetic of the model.

Bogotá, Colombia · Jitter Ingeniería SAS

[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--6483--790X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0003-6483-790X)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-novc-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/novc)
[![Email](https://img.shields.io/badge/email-nvasquezc%40ucentral.edu.co-555)](mailto:nvasquezc@ucentral.edu.co)

**Seeking a doctoral position** in efficient machine learning for embedded systems.

---

## Research direction

**Sequence models that keep their guarantees in fixed-point arithmetic.**
A model that listens to a sensor runs without a time limit, often on a microcontroller with
integer arithmetic. Rounding errors that a short test does not show can appear after many
steps. I study under which conditions the state error of a selective state-space model
(Mamba type) stays bounded, and what that costs in precision, memory and energy.

**Current result.** With stochastic rounding, I derived a probabilistic bound on the state
error of one layer and checked it over 10⁸ simulated steps on a synthetic signal.

**Open questions.** The multilayer case, trained models, real data and on-board measurements.

---

## On the bench

### [dc-motor-fault-detection](https://github.com/nvasquezc/dc-motor-fault-detection)
STM32F407VG test bench for DC drives in closed loop, where the controller can mask incipient
faults. A Kalman filter on the microcontroller estimates a disturbance that carries the
diagnostic information. During warm-up that estimate drifts more than a 0.5% fault would
move it, so a detector has to wait about 45 minutes or it will raise false alarms.
**Status:** firmware and acquisition working; fault dataset in progress.

[![Warm-up drift of the disturbance estimate over three hours](https://raw.githubusercontent.com/nvasquezc/dc-motor-fault-detection/main/docs/fig04_deriva.png)](https://github.com/nvasquezc/dc-motor-fault-detection)

<sub>Three hours of measurements at constant 50% duty. (a) Disturbance estimate and exponential fit, τ = 21.8 min. (b) Fit residuals. (c) Motor speed. (d) Deviation from steady state against the 3σ limit and a 0.5% fault. (e) Steady-state noise.</sub>

`C · STM32 HAL · DMA telemetry · Kalman filter · Python`

### [pid-panel-led](https://github.com/nvasquezc/pid-panel-led)
Thermal controller design for 120 VAC LED panels: phase-angle PID, zero-cross detection,
fault handling and a thermal failsafe independent of the microcontroller.
**Status:** electrical design and firmware complete; hardware validation pending.

`C++ · AC phase control · open hardware`

---

## Published software and data

### [ssm-fixedpoint-horizon](https://github.com/nvasquezc/ssm-fixedpoint-horizon) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25507692.svg)](https://doi.org/10.5281/zenodo.25507692)
Selective state-space recurrences in fixed point, with three bit-exact implementations and a
C99 kernel that compiles for Cortex-M4F and uses no multiplications in the recurrence.
**Status:** theory for one layer; a technical note is in preparation.

`Python · Numba · C99 · Cortex-M4F · CI`

### [urban-environmental-station](https://github.com/nvasquezc/urban-environmental-station) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22740967.svg)](https://doi.org/10.5281/zenodo.22740967)
A low-cost station I built, with its firmware and analysis chain: quality control, time-scale
separation and trend tests that account for autocorrelation. The long-term goal is to estimate
sensor drift without periodic recalibration.
**Status:** one uncalibrated node in Bogotá, 85 days analyzed, 96.5% completeness.

`Python · C++ · ESP8266/ESP32 · KiCad · CI`

### [inversion-ruteo-fluvial-co](https://github.com/nvasquezc/inversion-ruteo-fluvial-co) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23750301.svg)](https://doi.org/10.5281/zenodo.23750301)
Which parameters can a sensor network resolve, and where should the next sensor go? A
differentiable, mass-conserving river routing model with resolution analysis. D-optimal
placement gave lower error than gauging the largest rivers in 11 of 12 synthetic networks.
**Status:** synthetic study complete; inversion of real discharge data not started.

`Python · PyTorch · inverse problems · optimal experimental design · CI`

### [FireWatch-Colombia](https://github.com/nvasquezc/FireWatch-Colombia) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22565857.svg)](https://doi.org/10.5281/zenodo.22565857)
Can persistent heat sources be told apart from vegetation fires using only their
spatiotemporal signature? An audit of NASA FIRMS VIIRS detections, 2022 to 2025. The best
descriptor reaches an AUC of 0.98 overall and 0.69 among cells with 26 to 60 detections, so
much of the apparent separation reflects the number of detections.

`Python · geospatial analysis · stratified validation`

---

## How I work

- **Physical units over labels.** Thresholds are expressed in ohms, volts or degrees whenever possible.
- **Claims match evidence.** I separate what was measured, what was simulated and what is still open.
- **Safety lives in hardware.** The last line of protection should not depend on firmware.

## Tools

| Domain | Tools |
|---|---|
| Machine learning & data | Python, PyTorch, scikit-learn, pandas, Numba, Plotly |
| Embedded | C/C++, STM32 (HAL, DMA), ESP32, AVR |
| Estimation & control | Kalman filtering, PI/PID, system identification |
| Hardware | KiCad, oscilloscope, serial telemetry |
| Reproducibility | Git, uv, pytest, GitHub Actions, Zenodo |

## Background

- **MSc Data Analytics**, Universidad Central, Colombia
- **BSc Electronic Engineering**
- **8 years in IP/MPLS network engineering** for telecom operators
- **Engineering lead on client projects** at Jitter Ingeniería SAS
