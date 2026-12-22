# Néstor Oswaldo Vásquez Castro

**Electronic Engineer · MSc in Data Analytics**<br>
Jitter Ingeniería SAS · Bogotá, Colombia

[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--6483--790X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0003-6483-790X)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-novc-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/novc)
[![Email](https://img.shields.io/badge/email-nvasquezc%40ucentral.edu.co-555)](mailto:nvasquezc@ucentral.edu.co)

I work on machine learning for embedded systems: the model, the arithmetic it runs on, and the
electronics that produce its data.

## Deep learning on embedded hardware

### [Mamba-type models in fixed-point arithmetic](https://github.com/nvasquezc/ssm-fixedpoint-horizon)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25507692.svg)](https://doi.org/10.5281/zenodo.25507692)

Error bounds for selective state-space models running on integer hardware, with a C99 kernel for
Cortex-M4F that uses no multiplications in the recurrence. The bound for one layer is proved and
checked over 10⁸ steps. The multilayer case is open.

<a href="https://github.com/nvasquezc/ssm-fixedpoint-horizon"><img src="https://raw.githubusercontent.com/nvasquezc/ssm-fixedpoint-horizon/main/docs/figuras/01-teorema1-colas.png" width="100%" alt="State error of three rounding modes against the theoretical bound"></a>

<sub>(a) Frequency of large state errors against the Theorem 1 bound. (b) Largest error up to horizon T. Stochastic rounding in orange, nearest in blue, truncation in green.</sub>

## Electronics and firmware

### [Sensor node with battery backup](https://github.com/nvasquezc/urban-environmental-station)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22740967.svg)](https://doi.org/10.5281/zenodo.22740967)

Connected measurement node: ESP8266/ESP32 firmware, persistent queue against network loss, cloud
ingestion and Python analysis. In operation since September 2026, with 96.5% data completeness over
85 days. The gaps point to power outages, so I designed a Li-ion backup with power-path charging and a
5 V converter (schematic, revision A).

<a href="https://github.com/nvasquezc/urban-environmental-station"><img src="https://raw.githubusercontent.com/nvasquezc/urban-environmental-station/main/hardware/mini-ups/salida/mini_ups.svg" width="100%" alt="KiCad schematic of the battery backup"></a>

<sub>Battery backup schematic: USB-C input, BQ24075 charger, 18650 cells, BQ27441 fuel gauge and TPS63060 converter.</sub>

### [Industrial thermal controller](https://github.com/nvasquezc/pid-panel-led)

PID control of AC fans by phase angle for 120 VAC LED panels, with zero-cross calibration, eight fault
conditions and a thermal failsafe independent of the microcontroller.

### [Fault detection in DC motor drives](https://github.com/nvasquezc/dc-motor-fault-detection)

STM32F407 test bench with a Kalman observer, to detect degradation that the control loop hides.
Data collection in progress.

## Data analytics and modeling

### [Differentiable physics for inverse problems](https://github.com/nvasquezc/inversion-ruteo-fluvial-co)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23750301.svg)](https://doi.org/10.5281/zenodo.23750301)

A physical simulator written in PyTorch, differentiated end to end to recover hidden parameters from few
sensors, and to choose where to place new ones. Applied to river networks. D-optimal sensor placement gave
lower error than the usual heuristic in 11 of 12 synthetic networks.

<a href="https://github.com/nvasquezc/inversion-ruteo-fluvial-co"><img src="https://raw.githubusercontent.com/nvasquezc/inversion-ruteo-fluvial-co/main/results/e01_sintesis.png" width="100%" alt="Parameter resolution and effect of optimal sensor placement"></a>

<sub>(a) How well the data resolve each parameter. (b) Error difference between D-optimal placement and the heuristic; negative is better.</sub>

### [Detector validation under uneven sampling](https://github.com/nvasquezc/FireWatch-Colombia)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22565857.svg)](https://doi.org/10.5281/zenodo.22565857)

Analysis of four years of NASA satellite detections. The best descriptor reaches an AUC of 0.98 overall
and 0.69 among cells with 26 to 60 detections, so much of the apparent performance reflects sample size.

<a href="https://github.com/nvasquezc/FireWatch-Colombia"><img src="https://raw.githubusercontent.com/nvasquezc/FireWatch-Colombia/main/docs/figures/fig2_confusion_soporte.png" width="100%" alt="AUC of eight descriptors by number of detections per cell"></a>

<sub>(a) AUC of each descriptor by number of detections per cell. (b) AUC with 95% intervals for cells with 26 to 60 detections.</sub>

## Tools

Python, PyTorch, scikit-learn, pandas, Numba · C/C++, STM32, ESP32, AVR · KiCad, oscilloscope · Git, GitHub Actions, uv

Eight years of experience in IP/MPLS networks for telecom operators.

## Contact

Available for doctoral positions and research collaborations: nvasquezc@ucentral.edu.co
