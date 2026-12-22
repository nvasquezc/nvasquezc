<h1 align="center">Néstor Oswaldo Vásquez Castro</h1>

<p align="center">
<b>Electronic Engineer, MSc in Data Analytics</b><br>
Jitter Ingeniería SAS, Bogotá, Colombia<br>
<a href="https://orcid.org/0009-0003-6483-790X">ORCID 0009-0003-6483-790X</a> &nbsp;|&nbsp;
<a href="https://www.linkedin.com/in/novc">LinkedIn</a> &nbsp;|&nbsp;
<a href="mailto:nvasquezc@ucentral.edu.co">nvasquezc@ucentral.edu.co</a>
</p>

---

I study what happens to a sequence model when it leaves the workstation and has to run on a
microcontroller, in integer arithmetic, listening to a sensor that never stops. My training is in
electronics and in data analytics, and this problem needs both: the proof is about probability and the
failure is in the rounding of a register.

I have already started the first year of work of my doctoral proposal. **I am looking for a doctoral
program and a supervisor to continue it.**

## 1. Current research: state-space models in fixed point

The recurrence of a selective state-space model (Mamba type), with the transition restricted to powers
of two, needs only shifts and additions:

$$h_t = h_{t-1} - \mathcal{R}\left(2^{-k_t} h_{t-1}\right) + \mathcal{R}\left(2^{-k_t} x_t\right)$$

If $\mathcal{R}$ rounds to nearest, the state can stay trapped at a nonzero value after the input
vanishes. If $\mathcal{R}$ is stochastic, for one layer whose $k_t \le k_{\max}$ is set by the input, the
state error $e_t$ satisfies, at every step $t$,

$$P\left(|e_t| \ge \lambda\sqrt{2^{k_{\max}}}\right) \le 2\exp\left(-2\lambda^2\left(1-2^{-k_{\max}-1}\right)\right)$$

<img src="https://raw.githubusercontent.com/nvasquezc/ssm-fixedpoint-horizon/main/docs/figuras/01-teorema1-colas.png" width="100%" alt="Measured state error of three rounding modes against the theoretical bound">

**Figure 1.** One selective layer over 10⁸ steps. (a) Measured frequency of large errors against the bound
above. (b) Largest error up to step *T*. Round to nearest (blue) fails near step 1.5 × 10⁵, a point that a
test of 10⁴ steps does not reach. Stochastic rounding (orange) stays below the bound [1].

**Open problem.** With two layers, the rounding noise of the first changes the selection of the second.
That happens in 0.15% of the steps and produces the largest errors. Two remedies I tried, hysteresis and
dithering, did not reduce the worst case.

## 2. Previous work

**Inverse problems with differentiable physics.** I wrote a river routing model in PyTorch that conserves
mass by construction, and used its Jacobian to measure which parameters the sensors can resolve and where
to install the next ones [2].

<img src="https://raw.githubusercontent.com/nvasquezc/inversion-ruteo-fluvial-co/main/results/e01_sintesis.png" width="100%" alt="Parameter resolution against drainage area, and effect of D-optimal sensor placement">

**Figure 2.** Synthetic study with 12 networks and 720 reaches. (a) Parameter resolution grows with drainage
area. (b) D-optimal placement gives lower error than gauging the largest rivers in 11 of 12 networks.

**Validation of detectors.** I tested whether the persistence of a heat source in NASA VIIRS data identifies
its origin. The best descriptor has an AUC of 0.98, and 0.69 among cells with 26 to 60 detections [3].

<img src="https://raw.githubusercontent.com/nvasquezc/FireWatch-Colombia/main/docs/figures/fig2_confusion_soporte.png" width="100%" alt="AUC of eight descriptors by number of detections per cell">

**Figure 3.** (a) AUC of eight descriptors by number of detections per cell. (b) AUC and 95% intervals for the
26 to 60 group.

**Instrumentation.** I built a measurement node, firmware included, that has been running since September
2026. With 85 days of data, 23,658 records are worth about 119 independent ones, and that changes any
conclusion about sensor drift [4].

<img src="https://raw.githubusercontent.com/nvasquezc/urban-environmental-station/main/docs/figuras/02-persistencia-intradiaria.png" width="100%" alt="Autocorrelation of the residual after removing regimes longer than 24 hours">

**Figure 4.** Autocorrelation of the residual after a 24 h high-pass filter. Decorrelation time: 140 min.

## 3. Electronics

- [pid-panel-led](https://github.com/nvasquezc/pid-panel-led): phase-angle PID control for 120 VAC LED panels, with a thermal failsafe independent of the microcontroller.
- [dc-motor-fault-detection](https://github.com/nvasquezc/dc-motor-fault-detection): STM32F407 bench with a Kalman observer, for faults that the control loop hides. In progress.
- Eight years in IP/MPLS networks for telecom operators.

## 4. Doctoral research

I want to extend the single-layer result to deep networks, train models under those conditions, and
measure on real hardware what the guarantee costs in accuracy, memory and energy. If you work on
quantization, efficient sequence models or embedded control, I would like to hear from you:
[nvasquezc@ucentral.edu.co](mailto:nvasquezc@ucentral.edu.co).

## References

[1] Vásquez Castro, N. O. (2026). [ssm-fixedpoint-horizon](https://github.com/nvasquezc/ssm-fixedpoint-horizon). Zenodo. [10.5281/zenodo.25507692](https://doi.org/10.5281/zenodo.25507692)<br>
[2] Vásquez Castro, N. O. (2026). [inversion-ruteo-fluvial-co](https://github.com/nvasquezc/inversion-ruteo-fluvial-co). Zenodo. [10.5281/zenodo.23750301](https://doi.org/10.5281/zenodo.23750301)<br>
[3] Vásquez Castro, N. O. (2026). [FireWatch Colombia](https://github.com/nvasquezc/FireWatch-Colombia). Zenodo. [10.5281/zenodo.22565857](https://doi.org/10.5281/zenodo.22565857)<br>
[4] Vásquez Castro, N. O. (2026). [Urban Environmental Station](https://github.com/nvasquezc/urban-environmental-station). Zenodo. [10.5281/zenodo.22740967](https://doi.org/10.5281/zenodo.22740967)


## Contact

Available for doctoral positions and research collaborations: nvasquezc@ucentral.edu.co
