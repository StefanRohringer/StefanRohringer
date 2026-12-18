<h1 align="center">Stefan Rohringer</h1>

<p align="center"><a href="README.md">🇬🇧 English</a> · <b>🇩🇪 Deutsch</b></p>

<p align="center">
  <b>Robotics &amp; AI Architect</b><br>
  Computer Vision · Industrial Automation · Physical AI · Agentic AI
</p>

<p align="center">
  <a href="https://de.linkedin.com/in/stefan-rohringer-038741293"><img src="https://img.shields.io/badge/LinkedIn-Stefan%20Rohringer-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

<p align="center">
  <a href="#videos">🎬 Videos</a> ·
  <a href="#projekte">🛠️ Projekte</a> ·
  <a href="#schwerpunkte">🧠 Schwerpunkte</a>
</p>

---

<a name="videos"></a>

## 🎬 Videos

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="video-1.gif" width="100%" alt="Video: Claude schraubt eine Mutter auf">
      <p><sub>Vorschau im 3-fachen Zeitraffer · <a href="https://github.com/StefanRohringer/StefanRohringer/raw/main/video-1.mp4">🎥 Ganzes Video herunterladen (MP4)</a></sub></p>
      <h3>Claude schraubt: KI-Roboterarm dreht eine Mutter auf</h3>
      <p>Claude steuert den reBot und dreht eine M10-Mutter auf einen senkrechten Gewindebolzen. Die Mutter wird gegriffen und über die Stange gesetzt; am Kraftanstieg im Greifer erkennt er, dass sie aufsitzt. Dann dreht er sie mit 27 Griffen zu je 60°, also 4,5 Umdrehungen.</p>
      <p>
        <img src="https://img.shields.io/badge/Robotik-555?style=flat-square" alt="Robotik">
        <img src="https://img.shields.io/badge/Physical%20AI-555?style=flat-square" alt="Physical AI">
        <img src="https://img.shields.io/badge/Kraftsensorik-555?style=flat-square" alt="Kraftsensorik">
      </p>
      <p>Hardware: <a href="https://github.com/Seeed-Projects/reBot-DevArm">reBot DevArm von Seeed Studio</a></p>
    </td>
    <td width="50%" valign="top">
      <img src="video-2.gif" width="100%" alt="Video: Roboterarm legt ein Ei in den Eierkarton">
      <p><sub>Vorschau im 14-fachen Zeitraffer · <a href="https://github.com/StefanRohringer/StefanRohringer/raw/main/video-2.mp4">🎥 Ganzes Video herunterladen (MP4)</a></sub></p>
      <h3>Ganz vorsichtig: Roboterarm legt ein Ei in den Karton</h3>
      <p>Der reBot greift ein Ei von einem Ständer und legt es behutsam in einen Eierkarton.</p>
      <p>
        <img src="https://img.shields.io/badge/Robotik-555?style=flat-square" alt="Robotik">
        <img src="https://img.shields.io/badge/Physical%20AI-555?style=flat-square" alt="Physical AI">
        <img src="https://img.shields.io/badge/Greifen-555?style=flat-square" alt="Greifen">
      </p>
      <p>Hardware: <a href="https://github.com/Seeed-Projects/reBot-DevArm">reBot DevArm von Seeed Studio</a></p>
    </td>
  </tr>
</table>

---

<a name="projekte"></a>

## 🛠️ Projekte

### 🏭 Agentische Robotik

#### [muse-qc-cell](https://github.com/StefanRohringer/muse-qc-cell)

<table><tr>
<td width="67%"><img src="https://raw.githubusercontent.com/StefanRohringer/muse-qc-cell/main/docs/media/table_scan_10_parts.png" width="100%" alt="Tischkamera: zehn Teile auf dem Tisch erkannt, jedes mit ID und Position in Millimetern, daneben die beiden Sortierkisten und der Arm"></td>
<td width="33%"><img src="https://raw.githubusercontent.com/StefanRohringer/muse-qc-cell/main/docs/media/inspect_good_3_levers.png" width="100%" alt="Nahaufnahme der Armkamera: gehaltenes Teil, SAM 3.1 hat die drei Hebel markiert"></td>
</tr></table>

KI-Qualitätsprüfzelle für Spritzgussteile: Ein Muse-Spark-Agent steuert einen reBot Arm B601-DM, der jedes Teil vom Tisch greift. In einer Nahaufnahme zählt SAM 3.1 die Hebel, und das Teil landet in der Kiste für gute oder schlechte Teile. Den Auftrag kann man tippen oder sprechen. Echte Hardware, keine Simulation, die Sicherheitsregeln stecken im Code. Ergebnis: 10 von 10 Teilen richtig sortiert, im Dauerlauf mit Störungen 33 von 33 Zählungen richtig und nie ein schlechtes Teil in der guten Kiste. Gebaut für den Meta Global AI Developer Hackathon 2026.

<a href="https://youtu.be/iBYUEyhkhq8">🎥 Demo-Video (3 Min.)</a> · <a href="https://stefanrohringer.github.io/muse-qc-cell/">▶️ Demo-Seite mit einem echten Lauf</a>

<img src="https://img.shields.io/badge/Agentic%20AI-555?style=flat-square" alt="Agentic AI"> <img src="https://img.shields.io/badge/Computer%20Vision-555?style=flat-square" alt="Computer Vision"> <img src="https://img.shields.io/badge/Qualit%C3%A4tspr%C3%BCfung-555?style=flat-square" alt="Qualitätsprüfung"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Meta%20Hackathon%202026-0668E1?style=flat-square&logo=meta&logoColor=white" alt="Meta Hackathon 2026">

---

### 🦾 Robotik-Hardware

#### [Touch-Sensing Fin-Ray Gripper](https://github.com/StefanRohringer/Touch-Sensing-Fin-Ray-Gripper)

<table><tr>
<td width="50%"><img src="https://raw.githubusercontent.com/StefanRohringer/Touch-Sensing-Fin-Ray-Gripper/main/bilder/greifer.gif" width="100%" alt="Greifer schließt sich um eine Traube, bis alle vier Lamellen Kontakt melden, und greift dann mit dem Fingernagel ein SMD-Bauteil"></td>
<td width="50%"><img src="https://raw.githubusercontent.com/StefanRohringer/Touch-Sensing-Fin-Ray-Gripper/main/bilder/spot.gif" width="100%" alt="Kurze Demo: vier tastende Lamellen, Teil beim Schließen erkannt, Fingernagel für 0603-Bauteile, Ablegen beim Stapeln gespürt"></td>
</tr></table>

Greiferfinger mit Tastsinn für den Seeed reBot DevArm: Jeder Finger trägt zwei weiche Fin-Ray-Lamellen aus TPU, in jeder sitzt ein kleiner Magnet, dahinter ein Magnetometer (MLX90393). Alle vier Lamellen melden Kontakt einzeln, so spürt der Roboter beim Schließen, dass er das Teil hält, und beim Ablegen, dass es aufsetzt. Mit Fingernagel-Variante für winzige SMD-Bauteile (0603/0402), Druckdateien, Maßzeichnungen, Anschlussplan, interaktiver 3D-Ansicht, Firmware für den Raspberry Pi Pico und Live-Monitor für den PC.

<img src="https://img.shields.io/badge/3D--Druck-555?style=flat-square" alt="3D-Druck"> <img src="https://img.shields.io/badge/Taktile%20Sensorik-555?style=flat-square" alt="Taktile Sensorik"> <img src="https://img.shields.io/badge/MicroPython-2B2728?style=flat-square&logo=micropython&logoColor=white" alt="MicroPython"> <img src="https://img.shields.io/badge/Open%20Hardware-555?style=flat-square" alt="Open Hardware">

---

### 🤖 Lokale KI-Systeme

#### [QuLSI](https://github.com/StefanRohringer/QuLSI)

Quantized Local Superintelligence: selbst gehosteter KI-Assistent, der komplett auf eigener Hardware läuft. Lokales LLM, Sprache, Kameras, Gedächtnis, Mail, Kalender und Smart Home. ([Deutsche Doku](https://github.com/StefanRohringer/QuLSI/blob/main/README.de.md))

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Lokales%20LLM-555?style=flat-square" alt="Lokales LLM">

#### [holomem](https://github.com/StefanRohringer/holomem)

Zero-GPU-Hyperdimensional-Memory (VSA/HDC) für KI-Agenten in reinem Python + NumPy: 1,25 KB große holografische Episoden, `O(1)`-Vergessen, Analogien ohne LLM, interaktiver HTML-Visualizer, Embedding-Adapter (Ollama/OpenAI) und einsatzbereiter MCP-Server (`pip install holomem-vsa`, MIT).

<a href="https://pypi.org/project/holomem-vsa/">📦 PyPI (<code>holomem-vsa</code>)</a>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"> <img src="https://img.shields.io/badge/MCP-555?style=flat-square" alt="MCP"> <img src="https://img.shields.io/badge/Zero--GPU-555?style=flat-square" alt="Zero-GPU">

#### [me-system](https://github.com/StefanRohringer/me-system)

Deterministisches (12×7)+10-Wissensnetz aus technischen Dokumenten. Kein LLM, keine Cloud, läuft auf einem Raspberry Pi.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">

---

### 🔒 Sicherheit für KI-Agenten

#### [SealGate](https://github.com/StefanRohringer/SealGate)

```
KI-Modell  -->  SealGate  -->  echter MCP-Server
                Not-Aus        (Dateien, E-Mail, ERP, ...)
                signierte Regeln
                Eingabeprüfung
                Mengenbegrenzung
                Freigabe durch Menschen
                Schwärzen von Geheimnissen
                Prüfprotokoll
```

Sicherheits-Gateway für KI-Agenten nach dem Prinzip „Das Modell schlägt vor, eine vom Menschen signierte Regel entscheidet“. SealGate sitzt zwischen Agent und echtem MCP-Server und lässt nur durch, was die Regeln erlauben. Die Regeln sind mit Ed25519 signiert, haben ein Ablaufdatum und eine Seriennummer: Ändert jemand ein einziges Zeichen, wird alles abgelehnt. Große Bestellungen brauchen eine menschliche Freigabe, auch wenn man sie in viele kleine aufteilt. Mit eingebautem Benchmark gegen Prompt Injection: Ohne Schutz wurden 14 von 66 Angriffen wirklich ausgeführt, mit SealGate 0 von 66. Erlaubte Aufgaben klappten trotzdem in 47 von 48 Fällen.

<a href="https://github.com/StefanRohringer/SealGate/blob/main/RESULTS.md">📊 Messergebnisse</a> · <a href="https://github.com/StefanRohringer/SealGate/blob/main/SECURITY.md">🔐 Sicherheitshinweise</a>

<img src="https://img.shields.io/badge/Agentic%20AI-555?style=flat-square" alt="Agentic AI"> <img src="https://img.shields.io/badge/MCP-555?style=flat-square" alt="MCP"> <img src="https://img.shields.io/badge/Prompt%20Injection-555?style=flat-square" alt="Prompt Injection"> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"> <img src="https://img.shields.io/badge/Fail--Closed-555?style=flat-square" alt="Fail-Closed">

#### [me-guard](https://github.com/StefanRohringer/me-guard)

Lokales Vertrauens- und Integritätssystem für KI-Agenten-Skills: signiert, prüft und scannt Skills, bevor sie ausgeführt werden. 100 % offline und deterministisch.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Offline-555?style=flat-square" alt="Offline">

---

### 🖥️ Desktop-Automation & MCP

#### [linux-computer-use](https://github.com/StefanRohringer/linux-computer-use)

Eigenständige Linux-X11-Desktop-Steuerung als MCP-Server, CLI und Antigravity-Plugin: Smooth-Glide-Maussteuerung, Layout-bewusste XKB-Tastatur-Engine für deutsche Umlaute/QWERTZ ohne `xdotool`, Dual-View-Capture mit 1:1-Fovea-Ausschnitt, `(0, 0)`-Not-Aus sowie optionale lokale Platonic-JEPA-Vision (MIT).

<img src="https://img.shields.io/badge/Linux%20X11-555?style=flat-square&logo=linux&logoColor=white" alt="Linux X11"> <img src="https://img.shields.io/badge/MCP-555?style=flat-square" alt="MCP"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Desktop--Automation-555?style=flat-square" alt="Desktop-Automation">

---

### 🧪 Experimente

#### [binaer-experiment](https://github.com/StefanRohringer/binaer-experiment)

Kann ein LLM Programme direkt als Maschinencode schreiben? Testumgebung und Ergebnisse im Vergleich mit C.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Maschinencode-555?style=flat-square" alt="Maschinencode">

---

<a name="schwerpunkte"></a>

## 🧠 Schwerpunkte

<p>
  <img src="https://img.shields.io/badge/Robotik-555?style=for-the-badge" alt="Robotik">
  <img src="https://img.shields.io/badge/Computer%20Vision-555?style=for-the-badge" alt="Computer Vision">
  <img src="https://img.shields.io/badge/Industrial%20Automation-555?style=for-the-badge" alt="Industrial Automation">
  <img src="https://img.shields.io/badge/Physical%20AI-555?style=for-the-badge" alt="Physical AI">
  <img src="https://img.shields.io/badge/Agentic%20AI-555?style=for-the-badge" alt="Agentic AI">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/3D--Druck-555?style=for-the-badge" alt="3D-Druck">
</p>
