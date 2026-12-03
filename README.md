# Real-Time Face Liveness Detection System

A real-time face authentication and anti-spoofing pipeline designed to distinguish live human subjects from spoof attempts (printed photos, digital screen replays, and static masks) within a lightweight deployment footprint.

---

## Overview

Standard facial recognition systems are vulnerable to presentation attacks. This project adds a real-time liveness verification layer on top of face detection, optimized for low-latency execution and edge/browser deployment under a strict **5 MB model footprint**.

### Key Features
- **Real-Time Face Detection & Tracking:** Custom YOLO-based detection pipeline paired with OpenCV preprocessing for consistent bounding-box localization under varying lighting conditions.
- **Anti-Spoofing Liveness Verification:** Evaluates facial cues and frame-level features to classify live vs. spoofed inputs in real time.
- **Lightweight Model Optimization:** Exported and quantized inference graphs using **ONNX** and **Tensor.js** to keep deployment size under 5 MB without sacrificing frame rate.
- **Interactive Web Interface:** Built with **Streamlit** for live webcam testing, confidence score visualization, and rapid prototyping.

---

## Tech Stack

- **Language:** Python 3.9+
- **Computer Vision & Deep Learning:** YOLO, OpenCV, TensorFlow, ONNX, Tensor.js
- **Data Processing:** NumPy, Pandas
- **Web Interface / Serving:** Streamlit, Flask

---

## Project Structure

```text
Capstone/
├── train.py            # Model training and dataset preprocessing pipeline
├── yolo.py             # Custom YOLO face detection & liveness inference logic
├── streamlit_app.py    # Interactive Streamlit web application for live detection
└── README.md           # Project documentation
