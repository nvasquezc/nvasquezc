# Néstor Oswaldo Vásquez Castro

**Electronic Engineer · MSc in Data Analytics**<br>
Jitter Ingeniería SAS · Bogotá, Colombia

[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--6483--790X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0003-6483-790X)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-novc-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/novc)
[![Email](https://img.shields.io/badge/email-nvasquezc%40ucentral.edu.co-555)](mailto:nvasquezc@ucentral.edu.co)

**Electronic engineering.** Firmware for STM32, ESP32 and AVR, power electronics, PID control, Kalman
estimation and KiCad design. Eight years in IP/MPLS networks for telecom operators.

**Data analytics.** Machine learning, time series and geospatial analysis in Python, with validation by
time, space and strata.

## Published projects

### [Selective state-space models in fixed-point arithmetic](https://github.com/nvasquezc/ssm-fixedpoint-horizon)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25507692.svg)](https://doi.org/10.5281/zenodo.25507692)

State-error bounds for Mamba-type recurrences running on integer hardware, with a C99 kernel for
Cortex-M4F that uses no multiplications in the recurrence. The bound for one layer is proved and
checked over 10⁸ steps. The multilayer case is open.

<a href="https://github.com/nvasquezc/ssm-fixedpoint-horizon"><img src="https://raw.githubusercontent.com/nvasquezc/ssm-fixedpoint-horizon/main/docs/figuras/01-teorema1-colas.png" width="100%" alt="State error of three rounding modes against the theoretical bound"></a>

<sub>(a) Frequency of large state errors against the Theorem 1 bound. (b) Largest error up to horizon T. Stochastic rounding in orange, nearest in blue, truncation in green.</sub>

### [River routing inversion and gauge network design for Colombia](https://github.com/nvasquezc/inversion-ruteo-fluvial-co)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23750301.svg)](https://doi.org/10.5281/zenodo.23750301)

Differentiable Muskingum-Cunge routing in PyTorch, with resolution analysis to determine which river
reaches the gauges can constrain. In 12 synthetic networks, D-optimal gauge placement gave lower error
than gauging the largest rivers in 11. Inversion with real discharge data is the next phase.

<a href="https://github.com/nvasquezc/inversion-ruteo-fluvial-co"><img src="https://raw.githubusercontent.com/nvasquezc/inversion-ruteo-fluvial-co/main/results/fase0/fase0_cuencas_anidadas.png" width="100%" alt="Map of Colombian basins with nested gauging stations"></a>

<sub>(a) Colombian basins with at least three nested CAMELS-COL gauges: natural in blue, dam-regulated in orange, pilot basin outlined in black. (b) Nested gauges against basin area.</sub>

### [Persistent heat sources in NASA FIRMS fire detections](https://github.com/nvasquezc/FireWatch-Colombia)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22565857.svg)](https://doi.org/10.5281/zenodo.22565857)

Spatiotemporal analysis of VIIRS 375 m detections from 2022 to 2025, to separate persistent thermal
sources from vegetation fires. The best descriptor reaches an AUC of 0.98 overall and 0.69 among cells
with 26 to 60 detections, so much of the apparent separation reflects the number of detections per cell.

<p align="center"><a href="https://github.com/nvasquezc/FireWatch-Colombia"><img src="https://raw.githubusercontent.com/nvasquezc/FireWatch-Colombia/main/docs/figures/fig3_mapa.png" width="68%" alt="Map of VIIRS thermal detections and reference heat sources in Colombia"></a></p>

<sub>Presumed vegetation fires (gray) and FIRMS reference heat sources (colored by months of activity), 500 m grid.</sub>

### [Low-cost urban environmental station](https://github.com/nvasquezc/urban-environmental-station)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22740967.svg)](https://doi.org/10.5281/zenodo.22740967)

Hardware, firmware and analysis for a temperature, humidity and pressure node operating in Bogotá since
September 2026. Quality control, time-scale separation, trend testing with autocorrelation and 24-hour
forecasting. 85 days analyzed, 96.5% completeness. The node has not been calibrated yet.

<a href="https://github.com/nvasquezc/urban-environmental-station"><img src="https://raw.githubusercontent.com/nvasquezc/urban-environmental-station/main/docs/figuras/02-persistencia-intradiaria.png" width="100%" alt="Autocorrelation of intraday temperature residuals"></a>

<sub>Autocorrelation of the temperature residual after removing regimes longer than 24 h. The decorrelation time is 140 min.</sub>

## Other work

- [pid-panel-led](https://github.com/nvasquezc/pid-panel-led): PID thermal controller for 120 VAC LED panels, with phase-angle fan control and a hardware failsafe.
- [dc-motor-fault-detection](https://github.com/nvasquezc/dc-motor-fault-detection): test bench for faults in DC drives under closed-loop control. Data collection in progress.

## Contact

Available for doctoral positions and research collaborations: nvasquezc@ucentral.edu.co
