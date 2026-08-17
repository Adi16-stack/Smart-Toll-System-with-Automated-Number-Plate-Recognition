# Smart Toll System with Automated Number Plate Recognition (ANPR)

A Raspberry Pi-based automated toll gate system that detects vehicle number plates in real time using OpenCV and Tesseract OCR, and controls a motorized gate based on registered vehicle categories.

## Overview

A camera continuously streams video to a Flask web interface. Each frame is processed to locate and read the vehicle's number plate via classical computer vision (edge detection + contour analysis) and OCR. Depending on the vehicle's registered category, the system either opens the gate automatically, prompts for toll payment, or flags the vehicle as blacklisted.

## Key Features

- **Live video streaming** via a Flask-based web interface (MJPEG stream)
- **Number plate localization** using bilateral filtering, Canny edge detection, and contour analysis (filters candidate regions by 4-point approximation and aspect ratio)
- **OCR** via Tesseract, tuned for single-line alphanumeric plates
- **Automated gate control** — GPIO-driven DC motor with limit switches for open/close position feedback
- **Vehicle categories** — Local (auto-opens), Outside (requires toll payment), Blacklisted (flagged, gate stays shut)
- **Admin panel** — add/update vehicle records from the browser

## Hardware

| Component | Purpose |
|---|---|
| Raspberry Pi (Model B or similar) | Main controller running Flask + OpenCV |
| Camera module / USB camera | Captures live video feed |
| DC gear motor + driver | Drives the toll gate |
| Limit switches (x2) | Detect gate fully open / fully closed |

### GPIO Pin Map

| Signal | BCM Pin | Purpose |
|---|---|---|
| IN1 | 17 | Motor driver input 1 |
| IN2 | 27 | Motor driver input 2 |
| ENA | 18 | Motor PWM enable |
| S1 | 23 | Limit switch — gate closed |
| S2 | 24 | Limit switch — gate open |

## How It Works

1. Each video frame is converted to grayscale and smoothed with a bilateral filter to reduce noise while preserving edges
2. Canny edge detection + morphological closing highlights plate-like regions
3. Contours are sorted by area, and candidates are filtered for a 4-point polygon approximation with an aspect ratio between 2 and 5 (typical for number plates)
4. The candidate region is thresholded and passed to Tesseract (`--psm 7`, restricted to alphanumeric characters, since a plate is a single line of text)
5. The recognized plate is checked against the vehicle database, and the gate/payment logic runs accordingly

## Vehicle Categories

| Category | Behavior |
|---|---|
| `LOCAL` | Gate opens automatically, closes after 10s |
| `OUTSIDE` | Toll payment prompt shown on the web UI before gate opens |
| `BLACKLIST` | Gate stays shut, alert shown |

## Getting Started

```bash
pip install -r requirements.txt
python app.py
```

Then visit `http://<raspberry-pi-ip>:5000` in a browser for the live feed, and `/admin` to manage vehicle records.

**Note:** This project depends on `RPi.GPIO`, which requires actual Raspberry Pi hardware (GPIO simulation libraries can be substituted for development on a regular PC).

## Team

Built as a 3-member team project, covering computer vision/OCR, hardware/motor control, and the web interface.

## License

MIT
