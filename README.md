[![Milad Zarour, Gothenburg, Sweden. Automotive software and developer tools. Two 16-QAM signal plots at 20 dB and 5 dB. Open the simulator.](./assets/constellation.svg)](https://miladzarour.github.io/OFDM-Simulator/ofdm_simulator.html)

<p align="center">
  <a href="https://www.linkedin.com/in/milad-zarour-126767a1"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="mailto:miladzarour@hotmail.com"><strong>Email</strong></a> &nbsp;·&nbsp;
  <a href="https://www.upwork.com/freelancers/miladzarour"><strong>Upwork</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/MiladZarour?tab=repositories"><strong>Repositories</strong></a>
</p>

I'm a **senior hardware-in-the-loop (HIL) engineer and test lead** in Gothenburg, Sweden. I plan test coverage, turn vehicle requirements into automated tests and help teams reproduce failures across steering, braking, propulsion and body control software.

Outside the lab, I build [TermiGPT](https://www.termigpt.tech/), a local AI terminal, and [WaitTime](https://api.termigpt.tech/waittime/), an API that estimates wait times at busy places.

> **[Try my OFDM simulator](https://miladzarour.github.io/OFDM-Simulator/ofdm_simulator.html)** · [Source code](https://github.com/MiladZarour/OFDM-Simulator)
>
> To recreate the banner, leave **16-QAM** selected and lower the signal-to-noise ratio (SNR) from **20 dB** to **5 dB**. Watch the 16 clusters blur together and the bit error count rise.

## Automotive verification

Suppose a test rig simulates a door closing, but the controller still reports it as open. Did the electronic control unit (ECU) receive the signal? Did the response arrive too late? I line up CAN messages, diagnostic logs and test timestamps to find the first unexpected event.

My **[Python DLT Viewer](https://github.com/MiladZarour/Python_DLT-viewer)** lets you filter a Diagnostic Log and Trace (DLT) recording by controller, application, log level or time window. Select a message to compare its decoded contents with the raw bytes.

<details>
<summary><strong>Python example · Find timeout warnings and errors from one controller</strong></summary>

This example uses the viewer's [filter class](https://github.com/MiladZarour/Python_DLT-viewer/blob/main/core/dlt_filters.py) with a sample controller ID. It scans decoded messages one at a time.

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

## Full-stack projects and developer tools

| Project | What you can do |
| --- | --- |
| **[TermiGPT](https://www.termigpt.tech/)** | Describe a task in plain English, review the command and ask about errors. Run the model offline on Windows or Linux after setup. [See how it works](https://www.termigpt.tech/#how-it-works) |
| **[WaitTime API](https://api.termigpt.tech/waittime/)** | Estimate a wait, compare nearby places and find a quieter time to visit. [Quickstart](https://api.termigpt.tech/waittime/api-docs#quickstart) · [Interactive docs](https://api.termigpt.tech/waittime/docs) |
| **[ProofGarden](https://github.com/MiladZarour/ProofGarden)** | Investigate a [sample delivery message](https://github.com/MiladZarour/ProofGarden/blob/main/examples/suspicious-delivery-message.md), record evidence and export a Markdown report. [React and FastAPI architecture](https://github.com/MiladZarour/ProofGarden/blob/main/docs/architecture.md) |
| **[Moment](https://github.com/MiladZarour/moment-ai-slow-motion)** | Slow down a clip by 2×, 4× or 8× and compare the results with and without AI frame interpolation. [How I tested frame timing](https://github.com/MiladZarour/moment-ai-slow-motion/blob/main/VALIDATION.md) |

I built a **3D jewellery platform** with React, Three.js and Python and deployed it on Hetzner Cloud. I'm exploring **PixCrate**, a marketplace concept for game developers.

## Engineering toolkit

- **Vehicle testing** · CANoe, CAPL, vTESTstudio, SystemWeaver, XCP, MATLAB and Simulink
- **Software and automation** · Python, C++, Robot Framework, FastAPI, SQLite, JavaScript and TypeScript
- **Web and desktop** · React, Vite, Electron, Three.js, Tailwind CSS and Tkinter
- **DevOps and CI/CD** · Git, GitHub Actions, Docker, Ubuntu, Nginx and PowerShell

## Get in touch

Working on a test automation problem or a developer tool? [Email me](mailto:miladzarour@hotmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/milad-zarour-126767a1). I speak Arabic (native), Swedish (fluent) and English (professional).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MiladZarour/MiladZarour/output/github-contribution-grid-snake-dark.svg">
  <img alt="Animation of a snake moving across my GitHub contribution graph" src="https://raw.githubusercontent.com/MiladZarour/MiladZarour/output/github-contribution-grid-snake.svg" width="100%">
</picture>
