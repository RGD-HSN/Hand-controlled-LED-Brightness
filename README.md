# 🤚 Hand-Controlled LED Brightness

## Overview
This project uses **hand gestures** to control the brightness of multiple LEDs in real time.  
By measuring the distance between the **thumb and index finger** using **MediaPipe** and a webcam, the system maps the distance to LED brightness via **Arduino**.

---

## Features
- Real-time hand tracking using MediaPipe  
- Distance between thumb and index finger controls LED brightness  
- Controls multiple LEDs simultaneously  
- Contactless and intuitive interface  

---

## Hardware
- Arduino Uno  
- 6 LEDs  
- Resistors  

Install dependencies:
```bash
pip install opencv-python mediapipe pyfirmata numpy
