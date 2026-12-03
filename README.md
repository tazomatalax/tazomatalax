## Taz

Bioprocess engineering at the [Bioeconomy Science Institute](https://www.bioeconomyscience.co.nz/) (formerly Scion) in New Zealand. I build full-stack tooling for fermentation and lab automation, from custom sensor boards and firmware up to ML digital twins and live dashboards. Most of my work leans toward making lab hardware and process data more open, affordable, and usable in real time.

Roughly 2,000 commits a year across work and personal repos, lately on all of the below.

### What I'm working on

- **Bioreactor control systems:** [open-reactor-control-system](https://github.com/ScionResearch/open-reactor-control-system) — modular bioreactor firmware spanning three processors (real-time I/O MCU, control SBC, web layer) — and [BioControl-Platform](https://github.com/ScionResearch/BioControl-Platform) — web-based control for Sartorius Biostat D reactors.
- **Bioprocess digital twins:** streaming reactor telemetry into ML pipelines for live monitoring, sensor-drift detection, and training data curation.
- **Agentic CAD / plant-design-as-code:** [ChemE-as-Code](https://cheme-as-code.org) — deterministic bioprocess sizing, DEXPI P&ID validation and rendering, FreeCAD 3D generation, PLC code generation, and ASME BPE compliance checks. Plus [text-to-cad](https://github.com/tazomatalax/text-to-cad) agent skills for hardware design.
- **Open lab hardware:** a recurring theme. [Phenobottle](https://github.com/tazomatalax/Phenobottle) is an open Raspberry Pi photobioreactor for algae; [SABR](https://sabr-app.streamlit.app/) is a live, interactive bioreactor simulation with agent-assisted troubleshooting.
- **Side projects:** a tangential flow filtration (TFF) logging app on Google Play, a [multi-site homelab](https://github.com/tazomatalax/homelab-command-center) with real-time infrastructure sync, and agent tooling (MCP servers, Claude Code skills, GitHub-issues task tracking).

### Stack

- **Languages:** Python, TypeScript, C/C++ (firmware), Dart/Flutter, Rust (learning by building [SolidCraft](https://github.com/tazomatalax/solidcraft), a parametric CAD app in pure Rust)
- **Hardware:** Raspberry Pi, ESP32, RP2040, SAME51, Modbus/PLC, spectroscopy, lab sensors
