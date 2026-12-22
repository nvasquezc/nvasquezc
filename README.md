# Néstor Oswaldo Vásquez Castro

Electronic engineer, MSc in Data Analytics. Bogotá, Colombia.

I work on running state-space sequence models (Mamba-type) on microcontrollers, in fixed point and
without a limit on sequence length. With round-to-nearest, the state gets trapped in a dead zone of
2^(k-1) LSB; in my runs this appeared after about 150,000 steps, well beyond the length of a usual
test. With stochastic rounding, I have a bound on the state error for a single layer, checked over
10^8 steps. With two layers, the noise of the first changes the selection of the second, and I do not
have a satisfactory bound for that yet. That is the current problem.

Before this I spent eight years in IP/MPLS networks for telecom operators. I also design hardware and
firmware at Jitter Ingeniería.

**Software and data**

- Selective SSM recurrences in fixed point. [Code](https://github.com/nvasquezc/ssm-fixedpoint-horizon), [doi:10.5281/zenodo.25507692](https://doi.org/10.5281/zenodo.25507692)
- Differentiable river routing and sensor placement. [Code](https://github.com/nvasquezc/inversion-ruteo-fluvial-co), [doi:10.5281/zenodo.23750301](https://doi.org/10.5281/zenodo.23750301)
- Low-cost environmental station, in operation since September 2026. [Code](https://github.com/nvasquezc/urban-environmental-station), [doi:10.5281/zenodo.22740967](https://doi.org/10.5281/zenodo.22740967)
- Persistent heat sources in VIIRS fire detections. [Code](https://github.com/nvasquezc/FireWatch-Colombia), [doi:10.5281/zenodo.22565857](https://doi.org/10.5281/zenodo.22565857)

[ORCID](https://orcid.org/0009-0003-6483-790X) · [LinkedIn](https://www.linkedin.com/in/novc) · nvasquezc@ucentral.edu.co

## Tools

Python, PyTorch, scikit-learn, pandas, Numba · C/C++, STM32, ESP32, AVR · KiCad, oscilloscope · Git, GitHub Actions, uv

Eight years of experience in IP/MPLS networks for telecom operators.

## Contact

Available for doctoral positions and research collaborations: nvasquezc@ucentral.edu.co
