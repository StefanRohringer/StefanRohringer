<h1 align="center">Stefan Rohringer</h1>

<p align="center"><b>🇬🇧 English</b> · <a href="README.de.md">🇩🇪 Deutsch</a></p>

<p align="center">
  <b>Robotics &amp; AI Architect</b><br>
  Computer Vision · Industrial Automation · Physical AI · Agentic AI
</p>

<p align="center">
  <a href="https://de.linkedin.com/in/stefan-rohringer-038741293"><img src="https://img.shields.io/badge/LinkedIn-Stefan%20Rohringer-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

<p align="center">
  <a href="#videos">🎬 Videos</a> ·
  <a href="#projects">🛠️ Projects</a> ·
  <a href="#focus-areas">🧠 Focus Areas</a>
</p>

---

<a name="videos"></a>

## 🎬 Videos

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="video-1.gif" width="100%" alt="Video: Claude screws an M10 nut onto a threaded bolt">
      <p><sub>3× speed preview · <a href="https://github.com/StefanRohringer/StefanRohringer/raw/main/video-1.mp4">🎥 Download full video (MP4)</a></sub></p>
      <h3>Claude Screws a Nut: AI Robot Arm Fastens an M10 Nut</h3>
      <p>Claude controls the reBot arm to thread an M10 nut onto a vertical bolt. It picks the nut, lowers it onto the rod, detects seating from the gripper force rise, and fastens it in 27 turns of 60° each (4.5 full rotations).</p>
      <p>
        <img src="https://img.shields.io/badge/Robotics-555?style=flat-square" alt="Robotics">
        <img src="https://img.shields.io/badge/Physical%20AI-555?style=flat-square" alt="Physical AI">
        <img src="https://img.shields.io/badge/Force%20Sensing-555?style=flat-square" alt="Force Sensing">
      </p>
      <p>Hardware: <a href="https://github.com/Seeed-Projects/reBot-DevArm">reBot DevArm by Seeed Studio</a></p>
    </td>
    <td width="50%" valign="top">
      <img src="video-2.gif" width="100%" alt="Video: Robot arm gently places an egg into an egg carton">
      <p><sub>14× speed preview · <a href="https://github.com/StefanRohringer/StefanRohringer/raw/main/video-2.mp4">🎥 Download full video (MP4)</a></sub></p>
      <h3>Handle With Care: Robot Arm Places an Egg in a Carton</h3>
      <p>The reBot picks an egg from a stand and gently sets it down into an egg carton.</p>
      <p>
        <img src="https://img.shields.io/badge/Robotics-555?style=flat-square" alt="Robotics">
        <img src="https://img.shields.io/badge/Physical%20AI-555?style=flat-square" alt="Physical AI">
        <img src="https://img.shields.io/badge/Grasping-555?style=flat-square" alt="Grasping">
      </p>
      <p>Hardware: <a href="https://github.com/Seeed-Projects/reBot-DevArm">reBot DevArm by Seeed Studio</a></p>
    </td>
  </tr>
</table>

---

<a name="projects"></a>

## 🛠️ Projects

### 🏭 Agentic Robotics

#### [muse-qc-cell](https://github.com/StefanRohringer/muse-qc-cell)

<table><tr>
<td width="67%"><img src="https://raw.githubusercontent.com/StefanRohringer/muse-qc-cell/main/docs/media/table_scan_10_parts.png" width="100%" alt="Table camera: ten injection-molded parts detected with IDs and table millimeter coordinates next to the sorting boxes and robot arm"></td>
<td width="33%"><img src="https://raw.githubusercontent.com/StefanRohringer/muse-qc-cell/main/docs/media/inspect_good_3_levers.png" width="100%" alt="Arm camera close-up: held part with three levers boxed by SAM 3.1"></td>
</tr></table>

AI quality inspection cell for injection-molded parts: a Muse Spark agent drives a reBot Arm B601-DM that picks each part from the table, SAM 3.1 counts the levers in a close-up, and each part goes into the good or bad box. Typed or spoken orders, real hardware (no simulation), safety checks enforced in code. Measured results: **10/10 sorted correctly**, **33/33 lever counts correct** in a 34-part long run with disturbances, and zero bad parts in the good box. Built for the Meta Global AI Developer Hackathon 2026.

<a href="https://youtu.be/iBYUEyhkhq8">🎥 Demo video (3 min)</a> · <a href="https://stefanrohringer.github.io/muse-qc-cell/">▶️ Interactive replay page</a> · <a href="https://github.com/StefanRohringer/muse-qc-cell/releases/tag/demo-runs">🏷️ demo-runs release</a>

<img src="https://img.shields.io/badge/Agentic%20AI-555?style=flat-square" alt="Agentic AI"> <img src="https://img.shields.io/badge/Computer%20Vision-555?style=flat-square" alt="Computer Vision"> <img src="https://img.shields.io/badge/Quality%20Inspection-555?style=flat-square" alt="Quality Inspection"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Meta%20Hackathon%202026-0668E1?style=flat-square&logo=meta&logoColor=white" alt="Meta Hackathon 2026">

---

### 🦾 Robotics Hardware

#### [Touch-Sensing Fin-Ray Gripper](https://github.com/StefanRohringer/Touch-Sensing-Fin-Ray-Gripper)

<table><tr>
<td width="50%"><img src="https://raw.githubusercontent.com/StefanRohringer/Touch-Sensing-Fin-Ray-Gripper/main/bilder/greifer.gif" width="100%" alt="Gripper closing around a grape until all four lamellae report contact, then picking an SMD part with the fingernail"></td>
<td width="50%"><img src="https://raw.githubusercontent.com/StefanRohringer/Touch-Sensing-Fin-Ray-Gripper/main/bilder/spot.gif" width="100%" alt="V2.0-A showcase: 1-piece tapered TPU Fin-Ray fingers with decoupled magnet dome and 4x 3-axis Hall sensors"></td>
</tr></table>

Soft 3D-printed gripper fingers with a 3D magnetic sense of touch for the Seeed reBot DevArm (featured in Seeed's official *DIY Soft Finger* list). The **V2.0-A** upgrade introduces symmetrically tapered 1-piece TPU fingers with a decoupled magnet dome and 4× MLX90393 Hall sensors (plus classic V1.6-N twin lamellae and W2c SMD 0603/0402 fingernails). Includes STLs, DIN A3 blueprints, wiring diagrams, interactive 3D view, Raspberry Pi Pico MicroPython firmware, and PC live monitor.

<a href="https://github.com/StefanRohringer/Touch-Sensing-Fin-Ray-Gripper/releases/tag/v2.0-A">🏷️ v2.0-A release</a>

<img src="https://img.shields.io/badge/3D%20Printing-555?style=flat-square" alt="3D Printing"> <img src="https://img.shields.io/badge/Tactile%20Sensing-555?style=flat-square" alt="Tactile Sensing"> <img src="https://img.shields.io/badge/MicroPython-2B2728?style=flat-square&logo=micropython&logoColor=white" alt="MicroPython"> <img src="https://img.shields.io/badge/Open%20Hardware-555?style=flat-square" alt="Open Hardware">

---

### 🤖 Local AI & Memory

#### [QuLSI](https://github.com/StefanRohringer/QuLSI)

Quantized Local Superintelligence: self-hosted AI assistant running completely on your own hardware — local LLM, voice, cameras, memory, mail, calendar, and smart home with isolated Docker zones, manifest-enforced egress proxy, and Ed25519-signed connectors. ([English overview](https://github.com/StefanRohringer/QuLSI/blob/main/README.en.md))

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Local%20LLM-555?style=flat-square" alt="Local LLM"> <img src="https://img.shields.io/badge/Self--Hosted-555?style=flat-square" alt="Self-Hosted">

#### [holomem](https://github.com/StefanRohringer/holomem)

Zero-GPU Semantic Hyperdimensional Memory (VSA/HDC) for AI agents in pure Python + NumPy: 1.25 KB packed holographic episodes, `O(1)` surgical forgetting, zero-LLM Kanerva analogies, embedding adapters (Ollama/OpenAI), interactive HTML visualizer, and drop-in MCP server (`pip install holomem-vsa`, MIT).

<a href="https://pypi.org/project/holomem-vsa/">📦 PyPI (<code>holomem-vsa</code>)</a>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"> <img src="https://img.shields.io/badge/MCP-555?style=flat-square" alt="MCP"> <img src="https://img.shields.io/badge/Zero--GPU-555?style=flat-square" alt="Zero-GPU">

#### [me-system](https://github.com/StefanRohringer/me-system)

Deterministic `(12×7)+10` knowledge network built from technical documents. No LLM, no cloud, zero external dependencies — runs on a Raspberry Pi with SQLite.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">

---

### 🔒 AI Agent Security

#### [SealGate](https://github.com/StefanRohringer/SealGate)

```
AI model  -->  SealGate  -->  real MCP server
               emergency stop (files, email, ERP, ...)
               signed policy
               input checks
               rate limits
               human approval
               redaction
               audit log
```

Fail-closed MCP gateway for AI agents: *the model proposes, a human-signed policy decides.* Ed25519-signed policies with expiry and serial numbers, rolling-sum approval thresholds that hold across restarts and parallel gateways, optional private key on a USB stick, and an anchored hash-chained audit log. Includes a prompt injection & utility benchmark: 0/66 harmful calls executed with SealGate vs. 14/66 unprotected, with 47/48 legitimate tasks succeeding.

<a href="https://github.com/StefanRohringer/SealGate/blob/main/RESULTS.md">📊 Results</a> · <a href="https://github.com/StefanRohringer/SealGate/blob/main/SECURITY.md">🔐 Security Notes</a>

<img src="https://img.shields.io/badge/Agentic%20AI-555?style=flat-square" alt="Agentic AI"> <img src="https://img.shields.io/badge/MCP-555?style=flat-square" alt="MCP"> <img src="https://img.shields.io/badge/Prompt%20Injection-555?style=flat-square" alt="Prompt Injection"> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"> <img src="https://img.shields.io/badge/Fail--Closed-555?style=flat-square" alt="Fail-Closed">

#### [me-guard](https://github.com/StefanRohringer/me-guard)

Local trust and integrity system for AI agent skills: scans (Regex + AST), signs (Ed25519), and verifies skills offline before they run *(Beta / Experimental — see SealGate for the tested MCP gateway successor)*.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Offline-555?style=flat-square" alt="Offline">

---

### 🖥️ Desktop Automation & MCP

#### [linux-computer-use](https://github.com/StefanRohringer/linux-computer-use)

Standalone Linux X11 desktop control packaged as an MCP server, CLI, and Antigravity plugin: smooth-glide mouse control, layout-aware XKB keyboard engine for German QWERTZ/UTF-8 without `xdotool`, Dual-View capture with a 1:1 Fovea crop, `(0, 0)` emergency fail-safe, and optional local Platonic JEPA vision (MIT).

<img src="https://img.shields.io/badge/Linux%20X11-555?style=flat-square&logo=linux&logoColor=white" alt="Linux X11"> <img src="https://img.shields.io/badge/MCP-555?style=flat-square" alt="MCP"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Desktop%20Automation-555?style=flat-square" alt="Desktop Automation">

---

### 🧪 Experiments

#### [binaer-experiment](https://github.com/StefanRohringer/binaer-experiment)

Can an LLM write executable programs directly as raw x86-64 ELF64 machine code? Test bench and results compared with compiled C (Claude Opus 5.5, Opus 4.8, and 1-bit quantized Bonsai 27B). Documentation in German.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Machine%20Code-555?style=flat-square" alt="Machine Code">

---

<a name="focus-areas"></a>

## 🧠 Focus Areas

<p>
  <img src="https://img.shields.io/badge/Robotics-555?style=for-the-badge" alt="Robotics">
  <img src="https://img.shields.io/badge/Computer%20Vision-555?style=for-the-badge" alt="Computer Vision">
  <img src="https://img.shields.io/badge/Industrial%20Automation-555?style=for-the-badge" alt="Industrial Automation">
  <img src="https://img.shields.io/badge/Physical%20AI-555?style=for-the-badge" alt="Physical AI">
  <img src="https://img.shields.io/badge/Agentic%20AI-555?style=for-the-badge" alt="Agentic AI">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/3D%20Printing-555?style=for-the-badge" alt="3D Printing">
</p>
