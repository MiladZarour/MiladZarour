<h1 align="center">Milad Zarour</h1>
<p align="center"><strong>Automotive Software Engineering · HIL Verification · AI & Developer Tools</strong><br>Gothenburg, Sweden</p>

<p align="center">
  <a href="https://www.linkedin.com/in/milad-zarour-126767a1"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&amp;logo=linkedin&amp;logoColor=white"></a>
  <a href="mailto:miladzarour@hotmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-26384A?style=flat-square&amp;logo=maildotru&amp;logoColor=white"></a>
  <a href="https://www.upwork.com/freelancers/miladzarour"><img alt="Upwork" src="https://img.shields.io/badge/Upwork-108A00?style=flat-square&amp;logo=upwork&amp;logoColor=white"></a>
  <a href="https://github.com/MiladZarour?tab=repositories"><img alt="Repositories" src="https://img.shields.io/badge/Repositories-26384A?style=flat-square&amp;logo=github&amp;logoColor=white"></a>
</p>

[![Engineering banner: 16-QAM constellations at 20 dB and 5 dB](./assets/constellation.svg)](https://miladzarour.github.io/OFDM-Simulator/ofdm_simulator.html)

I’m a **senior hardware-in-the-loop (HIL) engineer and test lead**. I turn vehicle requirements into automated tests, investigate complex ECU behavior and help teams reproduce failures across steering, braking, propulsion and body control software.

Beyond automotive verification, I build local AI applications, developer tools, interactive simulations and full-stack products. I value reproducible tests, explainable results and software that solves practical problems.

## Featured projects

<p align="center">
  <a href="https://www.termigpt.tech/"><img width="48%" src="./assets/project-termigpt.svg" alt="TermiGPT — Natural language to terminal commands"></a>
  <a href="https://github.com/MiladZarour/Python_DLT-viewer"><img width="48%" src="./assets/project-dlt.svg" alt="Python DLT Viewer — Decode, filter and investigate ECU logs"></a>
</p>

<p align="center">
  <a href="https://api.termigpt.tech/waittime/docs"><img width="48%" src="./assets/project-waittime.svg" alt="WaitTime API — Explore predicted waiting times"></a>
  <a href="https://github.com/MiladZarour/moment-ai-slow-motion"><img width="48%" src="./assets/project-moment.svg" alt="Moment — GPU-powered slow motion and clip export"></a>
</p>

<p align="center">
  <a href="https://github.com/MiladZarour/ProofGarden"><img width="48%" src="./assets/project-proofgarden.svg" alt="ProofGarden — Structured evidence and transparent analysis"></a>
  <a href="https://miladzarour.github.io/OFDM-Simulator/ofdm_simulator.html"><img width="48%" src="./assets/project-ofdm.svg" alt="OFDM Simulator — Explore modulation and noisy channels"></a>
</p>

| Project | Try it / technical details |
| --- | --- |
| **TermiGPT** | [Website](https://www.termigpt.tech/) · [How it works](https://www.termigpt.tech/#how-it-works) |
| **Python DLT Viewer** | [Source code](https://github.com/MiladZarour/Python_DLT-viewer) · [Parser tests](https://github.com/MiladZarour/Python_DLT-viewer/blob/main/tests/test_dlt_message.py) |
| **WaitTime API** | [API overview](https://api.termigpt.tech/waittime/) · [Quickstart](https://api.termigpt.tech/waittime/api-docs#quickstart) · [Interactive docs](https://api.termigpt.tech/waittime/docs) |
| **Moment** | [Source code](https://github.com/MiladZarour/moment-ai-slow-motion) · [Frame-timing validation](https://github.com/MiladZarour/moment-ai-slow-motion/blob/main/VALIDATION.md) |
| **ProofGarden** | [Sample investigation](https://github.com/MiladZarour/ProofGarden/blob/main/examples/suspicious-delivery-message.md) · [Architecture](https://github.com/MiladZarour/ProofGarden/blob/main/docs/architecture.md) |
| **OFDM Simulator** | [Interactive demo](https://miladzarour.github.io/OFDM-Simulator/ofdm_simulator.html) · [Source code](https://github.com/MiladZarour/OFDM-Simulator) |

## Engineering in motion

<p align="center">
  <a href="https://miladzarour.github.io/OFDM-Simulator/ofdm_simulator.html"><img src="./assets/qam-noise.gif" width="720" alt="Animated 16-QAM illustration: stable reference constellation on the left and increasing then decreasing noise on the right"></a>
</p>

<p align="center"><strong>Clean reference ··· Variable channel noise</strong><br><sub>Synthetic 16-QAM illustration, not a simulator screen recording.</sub></p>

**Try it yourself:** Open the [live OFDM simulator](https://miladzarour.github.io/OFDM-Simulator/ofdm_simulator.html), select 16-QAM and reduce the signal-to-noise ratio from 20 dB to 5 dB. Observe how the clusters spread and the bit error count changes.

## Automotive software verification

| Focus | Engineering practice |
| --- | --- |
| HIL & component testing | Requirements analysis, test planning, automated verification |
| Vehicle communication | CAN, XCP, ECU signals, diagnostic logs |
| Functional domains | Steering, braking, propulsion, body control |
| Failure investigation | Correlate CAN messages, DLT logs and test timestamps |

Suppose a test rig simulates a door closing, but the controller still reports it as open. Did the ECU receive the signal? Was its response delayed? I correlate the available evidence to identify the first unexpected event.

My [Python DLT Viewer](https://github.com/MiladZarour/Python_DLT-viewer) filters Diagnostic Log and Trace recordings by controller, application, log level and time window, with access to decoded contents and raw bytes.

<details>
<summary><strong>Technical example · Find ECU timeout warnings and errors</strong></summary>

The example uses a sample ECU ID and the viewer’s [filter class](https://github.com/MiladZarour/Python_DLT-viewer/blob/main/core/dlt_filters.py).

```python
from core.dlt_filters import DLTFilter


def find_timeouts(messages, ecu_id="VCU1"):
    rule = DLTFilter()
    rule.set_ecu_filter([ecu_id])
    rule.set_log_level_filter(["WARN", "ERROR"])
    rule.set_payload_filter("timeout")
    return filter(rule.matches, messages)
```

[Message parser](https://github.com/MiladZarour/Python_DLT-viewer/blob/main/core/dlt_message.py) · [Parser tests](https://github.com/MiladZarour/Python_DLT-viewer/blob/main/tests/test_dlt_message.py)

</details>

## Engineering toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,js,ts,react,fastapi,sqlite,vite,electron,threejs,tailwind,docker,git,githubactions,linux,nginx&amp;perline=8" alt="Python, C++, JavaScript, TypeScript, React, FastAPI, SQLite, Vite, Electron, Three.js, Tailwind, Docker, Git, GitHub Actions, Linux and Nginx">
</p>

| Area | Technologies |
| --- | --- |
| **Automotive & HIL** | CANoe · CAPL · vTESTstudio · SystemWeaver · XCP · MATLAB · Simulink |
| **Software & automation** | Python · C++ · Robot Framework · FastAPI · SQLite · JavaScript · TypeScript |
| **Web & desktop** | React · Vite · Electron · Three.js · Tailwind CSS · Tkinter |
| **Infrastructure & CI/CD** | Git · GitHub Actions · Docker · Ubuntu · Nginx · PowerShell |

## Beyond the lab

**Local AI:** TermiGPT focuses on natural-language assistance for terminal tasks; Moment compares conventional slowdown with AI frame interpolation and supports local clip export.

**Full-stack development:** I built a 3D jewellery platform using React, Three.js and Python, deployed on Hetzner Cloud. I’m also exploring PixCrate, a marketplace concept for game developers.

## Technical watchlist

Two external educational videos that provide background on the fields I work in. These are not recordings of my own projects.

<p align="center">
  <a href="https://www.youtube.com/watch?v=oYps7vT708E"><img width="46%" src="https://i.ytimg.com/vi/oYps7vT708E/mqdefault.jpg" alt="Watch CAN Bus Explained by CSS Electronics on YouTube"></a>
  <a href="https://www.youtube.com/watch?v=aircAruvnKk"><img width="46%" src="https://i.ytimg.com/vi/aircAruvnKk/mqdefault.jpg" alt="Watch But what is a neural network by 3Blue1Brown on YouTube"></a>
</p>

| Automotive communication | AI fundamentals |
| --- | --- |
| [CAN Bus Explained — CSS Electronics](https://www.youtube.com/watch?v=oYps7vT708E) | [But what is a neural network? — 3Blue1Brown](https://www.youtube.com/watch?v=aircAruvnKk) |

## GitHub activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MiladZarour/MiladZarour/output/github-contribution-grid-snake-dark.svg">
    <img alt="Animated GitHub contribution graph" src="https://raw.githubusercontent.com/MiladZarour/MiladZarour/output/github-contribution-grid-snake.svg" width="100%">
  </picture>
</p>

<p align="center"><a href="https://github.com/MiladZarour?tab=repositories"><strong>Browse all repositories</strong></a> · <a href="https://github.com/MiladZarour?tab=overview"><strong>Contribution activity</strong></a></p>

## Get in touch

Interested in automotive software verification, test automation, local AI or developer tools? [Email me](mailto:miladzarour@hotmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/milad-zarour-126767a1).

**Languages:** Arabic (native) · Swedish (fluent) · English (professional).
