# ApexTelemetry

**External racing telemetry and driver performance analysis for games without a native telemetry API.**

ApexTelemetry is an experimental Python project that brings motorsport-inspired data acquisition and performance analysis to accessible racing games. Initially developed for **Formula Legacy on Roblox**, it combines computer vision, optical character recognition (OCR), driving-input sampling and numerical data analysis to reconstruct telemetry from the information available on screen.

The long-term goal is to build a virtual race engineer capable of comparing laps, identifying time losses and delivering evidence-based driving feedback — without requiring a dedicated racing simulator or expensive hardware.

![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D4)
![Status](https://img.shields.io/badge/Status-Experimental-orange)

## Public repository status

> **Documentation only:** the current public repository contains this README, not the application source, dependency manifest or verification record. The feature and validation descriptions below refer to the documented prototype, not code available to clone and execute here. Installation instructions are a reference for a future source release.

## Features

| Capability | Status |
| --- | --- |
| HUD recognition: speed, RPM, gear, energy indicator and lap timer | Prototype |
| Driving-input sampling (W, A, S, D) | Implemented; live validation pending |
| Timestamped CSV session data | Implemented |
| Manual lap marking | Implemented |
| Telemetry plots and basic lap summaries | Implemented |
| Desktop dashboard and automatic lap detection | Planned |
| Lap alignment, corner analysis and virtual race engineer | Planned |

The energy indicator has not yet been confirmed to represent ERS. Brake bias, differential settings, tyre information and exact track position are not currently recorded.

## How it works

```mermaid
flowchart LR
    A[Visible game HUD] --> B[Screen capture and OCR]
    C[Driving inputs] --> D[Input sampling]
    B --> E[Timestamped session data]
    D --> E
    E --> F[Telemetry plots and lap summaries]
    F -. Future development .-> G[Virtual race engineer]
```

ApexTelemetry is a passive external application. It does not inject code, read game memory, modify the Roblox client or automate gameplay. It samples only configured driving keys and lap controls while the Roblox window is in the foreground and recording is active. Screen captures are processed in memory; the prototype does not save them to disk.

## Planned public setup (source release pending)

### Requirements

- Windows (for live recording)
- Python 3.11 or 3.12 recommended
- [Tesseract OCR](https://tesseract-ocr.github.io/tessdoc/Installation.html), installed separately from the Python package
- Formula Legacy with the HUD visible, preferably in fullscreen 16:9

### Installation

Open PowerShell in the repository directory:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

If Tesseract is not found automatically, set the executable path before running ApexTelemetry (adjust the path to your installation):

```powershell
$env:TESSERACT_CMD = 'C:\Program Files\Tesseract-OCR\tesseract.exe'
& $env:TESSERACT_CMD --version
```

### Record a session

```powershell
.\.venv\Scripts\python.exe apex.py record sessions/practice01
```

Focus the Roblox window and drive normally. Use a new session directory for each recording.

| Key | Action |
| --- | --- |
| W / S | Acceleration / braking command |
| A / D | Left / right steering command |
| F8 | Mark a start/finish line crossing |
| F9 | Stop recording |

The default HUD sampling target is 4 Hz; actual frequency depends on OCR processing time and hardware. The `--hz` and `--monitor` options allow adjustment. Do not type in the in-game chat while recording.

### Generate a report

```powershell
.\.venv\Scripts\python.exe apex.py report sessions/practice01
```

| Output | Content |
| --- | --- |
| `inputs.csv` | Timestamped digital driving inputs |
| `hud.csv` | HUD readings and timestamps |
| `laps.csv` | Manual lap markers |
| `lap_summary.csv` | Lap duration, sampled top speed, coasting fraction and data coverage |
| `report.png` | Speed, RPM, gear and input traces |

To test OCR separately with a screenshot:

```powershell
.\.venv\Scripts\python.exe apex.py read 'C:\path\to\screenshot.png'
```

## Engineering approach

The project explores vehicle dynamics, signal processing, numerical methods and driver performance analysis. Future releases aim to estimate distance travelled by integrating measured speed, derive longitudinal acceleration from speed changes, align comparable laps and quantify time losses within track segments.

These estimates will be subject to sampling errors, OCR uncertainty and the availability of track references. Digital keyboard inputs represent driver commands, not measured pedal travel or actual steering angle. Distance travelled is not equivalent to exact track position.

## Technology stack

Python · NumPy · pandas · Pillow · Tesseract OCR / pytesseract · MSS · Matplotlib

Planned extensions include signal filtering, computer vision-based track recognition and an interactive desktop dashboard.

## Roadmap

- [x] Initial screenshot-based HUD recognition
- [x] Timestamped data recording prototype and manual lap markers
- [x] Basic offline session reporting
- [ ] Validate live capture and improve Windows installation and diagnostics
- [ ] Build a desktop user interface and configurable HUD profiles
- [ ] Detect and validate laps automatically
- [ ] Compare laps and estimate track-segment time losses
- [ ] Generate post-session driving feedback and setup comparisons
- [ ] Extend support to additional racing games

## Validation and limitations

The initial OCR prototype was checked against two 1920×1080 Formula Legacy screenshots. Basic reports were generated using synthetic session data. This does not establish general OCR accuracy or validate live capture in a real game session. Missing or invalid readings are stored as empty fields rather than fabricated values. The verification record and source code have not yet been published in this repository.

## Disclaimer

ApexTelemetry is an independent educational project and is not affiliated with Roblox, Formula Legacy or any motorsport organization. Use it only where permitted by the game and platform rules. The project does not attempt to bypass anti-cheat systems, and compatibility with future game updates is not guaranteed.
