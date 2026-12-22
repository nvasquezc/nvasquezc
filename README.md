# Néstor Oswaldo Vásquez Castro

**Electronic Engineer, MSc in Data Analytics.** Bogotá, Colombia
<br><sub>[ORCID](https://orcid.org/0009-0003-6483-790X) &nbsp; [LinkedIn](https://www.linkedin.com/in/novc) &nbsp; [nvasquezc@ucentral.edu.co](mailto:nvasquezc@ucentral.edu.co)</sub>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ssm-dark.png"><img align="right" width="400" hspace="24" src="assets/ssm-light.png" alt="Largest state error up to step T for three rounding modes, against the bound"></picture>

I study what happens to a sequence model when it leaves the workstation and has to run on a
microcontroller, in integer arithmetic, listening to a sensor that never stops.

The figure is one layer of a Mamba-type model over 10⁸ steps. With the usual rounding, in blue, everything
looks fine until step 150,000, and then the state is trapped. With stochastic rounding, in orange, it stays
under a bound that I can prove. The dashed line is that bound.

With two layers I cannot prove it yet. The noise of the first changes the decisions of the second, and the
two remedies I have tried did not help. That is the problem I want to take to a doctorate.

[Code and proofs](https://github.com/nvasquezc/ssm-fixedpoint-horizon) &nbsp; [10.5281/zenodo.25507692](https://doi.org/10.5281/zenodo.25507692)

<br clear="all">

$$h_t = h_{t-1} - \mathcal{R}\left(2^{-k_t} h_{t-1}\right) + \mathcal{R}\left(2^{-k_t} x_t\right) \qquad\qquad P\left(|e_t| \ge \lambda\sqrt{2^{k_{\max}}}\right) \le 2\exp\left(-2\lambda^2\left(1-2^{-k_{\max}-1}\right)\right)$$

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/sensors-dark.png"><img align="left" width="360" hspace="24" src="assets/sensors-light.png" alt="Error difference between D-optimal placement and gauging the largest rivers in twelve networks"></picture>

### Where to put the next sensor

I wrote a river routing model in PyTorch that conserves mass by construction, and used its Jacobian to ask
what the existing sensors can resolve. Choosing new sites by information gave lower error than choosing the
largest rivers in 11 of 12 synthetic networks.

[Code](https://github.com/nvasquezc/inversion-ruteo-fluvial-co) &nbsp; [10.5281/zenodo.23750301](https://doi.org/10.5281/zenodo.23750301)

<br clear="all">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/auc-dark.png"><img align="right" width="400" hspace="24" src="assets/auc-light.png" alt="AUC of eight descriptors by number of detections per cell"></picture>

### Fire, or a heat source that never moves

In four years of NASA fire detections, one descriptor separated persistent heat sources from vegetation fires
with an AUC of 0.98. Among cells with 26 to 60 detections it drops to 0.69. Much of the difference was simply how
many times each cell had been seen.

[Code](https://github.com/nvasquezc/FireWatch-Colombia) &nbsp; [10.5281/zenodo.22565857](https://doi.org/10.5281/zenodo.22565857)

<br clear="all">

### A node that has been measuring since September

I built the node, wrote its firmware and analyze what it sends. In 85 days it stored 23,658 records.
Because of autocorrelation they are worth about 119 independent ones, which is the number that matters when
testing for sensor drift.

[Code](https://github.com/nvasquezc/urban-environmental-station) &nbsp; [10.5281/zenodo.22740967](https://doi.org/10.5281/zenodo.22740967)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/node-dark.png"><img width="100%" src="assets/node-light.png" alt="Autocorrelation of the temperature residual, decorrelation time 140 minutes"></picture>

### On the bench

A [thermal controller](https://github.com/nvasquezc/pid-panel-led) for 120 VAC LED panels, with a failsafe that
does not depend on the microcontroller. A [DC motor bench](https://github.com/nvasquezc/dc-motor-fault-detection)
with an STM32F407, to find faults that the control loop hides, still collecting data. Before that, eight years
in IP/MPLS networks for telecom operators.

### Doctorate

I have already started the first year of work of my proposal: the theory for one layer, the code and the
experiments. What follows is several layers, trained models, and measuring on real hardware what the guarantee
costs in memory and energy. If you supervise work on quantization, efficient sequence models or embedded
systems, [write to me](mailto:nvasquezc@ucentral.edu.co).
