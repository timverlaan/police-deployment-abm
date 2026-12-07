# Police deployment and emergency response times: an agent-based model

[![Article](https://img.shields.io/badge/J%20Quant%20Criminol-10.1007%2Fs10940--025--09643--5-1f4e79)](https://doi.org/10.1007/s10940-025-09643-5)
[![Preprint](https://img.shields.io/badge/Preprint-free%20to%20read-2e7d32)](https://doi.org/10.21203/rs.3.rs-8031427/v1)
[![Preregistration](https://img.shields.io/badge/OSF-preregistered-blue)](https://doi.org/10.17605/OSF.IO/A2QR7)
[![NetLogo](https://img.shields.io/badge/NetLogo-6.2.2-6a4c93)](https://ccl.northwestern.edu/netlogo/)

Materials for:

> Verlaan, T., Birks, D., & van der Mei, R. (2025). The effect of police deployment strategy on emergency response times: An agent-based modelling investigation. *Journal of Quantitative Criminology*. https://doi.org/10.1007/s10940-025-09643-5

This NetLogo model replays a full year of real emergency calls (District Utrecht-Oost, the
Netherlands, 2019) on the real street network. It tests how the way idle police units are deployed
changes response times. Compared with random patrol:

- **stationary deployment** cut mean response times by 35%;
- **last location deployment** cut them by 13%.

The advantage was largest in rural areas and at low police capacity.

![Model overview: input data, pre-processing, agent-based model, output](docs/figures/model-overview.svg)

## How the model works

Every second of 2019 (one tick), three things happen:

- Calls appear at their historical time and place.
- The dispatcher sends free units of the same Basisteam, or queues the call: priority 1 first, then first come, first served.
- Units drive the fastest route, stay on scene for the recorded time, and then follow the deployment strategy under test.

![Model dynamics: call handling, unit states and the three deployment strategies](docs/figures/model-dynamics.svg)

| | |
| --- | --- |
| Area | District Utrecht-Oost: four Basisteams (police station areas), urban and rural |
| Calls | 30,380 incidents and 38,893 dispatches (2019, after cleaning) |
| Street network | OpenStreetMap "drive" network via OSMnx: length, speed and direction per segment |
| Time step | 1 tick = 1 second; 31,708,801 ticks per run |
| Experiment | 3 deployment strategies × 1–10 units per Basisteam = 30 scenarios |
| Outcomes | Mean response time, % fast (< 3 min), % late (> 13 min), for priority-1 calls |
| Moderators | Urbanisation, call volume per shift, police capacity |

The full description, in the standard ODD format for agent-based models, is in
[`docs/model-description.md`](docs/model-description.md).

## Contents

| Path | What it is |
| --- | --- |
| [`docs/model-description.md`](docs/model-description.md) | Model description following the ODD protocol (purpose, entities, scheduling, submodels, experiments, output) |
| [`docs/preregistration.md`](docs/preregistration.md) | Copy of the OSF preregistration (June 2024): hypotheses, design and analysis plan |
| [`docs/figures/`](docs/figures) | Schematics of the model (SVG) |
| [`CITATION.cff`](CITATION.cff) | Machine-readable citation |

**Not yet included:** the NetLogo model (`.nlogo`) and the pre-processing and analysis scripts. The
article states they will be released in this repository. The calls-for-service data are
pseudonymised records from the Dutch Police and are not included.

## Background

- Preregistration on OSF: [doi.org/10.17605/OSF.IO/A2QR7](https://doi.org/10.17605/OSF.IO/A2QR7) (project [osf.io/yrwdp](https://osf.io/yrwdp))
- Blog (Dutch): [Computersimulatiemodel reactietijden bij noodhulp](https://blog.nscr.nl/2024/01/09/work-in-progress-computersimulatiemodel-reactietijden-bij-noodhulp/), NSCR, 2024
- Related review: [Predictors of police response time](https://github.com/timverlaan/police-response-time-review) (Verlaan & Ruiter, *Crime Science*, 2023)
- Tool for running NetLogo on HPC clusters: [NetLogo-HPC](https://github.com/timverlaan/NetLogo-HPC)

## Citation

Please cite the article above. A machine-readable citation is in [`CITATION.cff`](CITATION.cff).

## Contact

Tim Verlaan · [timverlaan.github.io](https://timverlaan.github.io)
