# AI Pothole Detection System

A computer-vision prototype that uses a YOLO object-detection model behind a Flask interface to inspect uploaded road images and display annotated detections for human review.

## Current workflow
1. Upload a JPG, PNG or WEBP road image.
2. The Flask application validates the upload and passes it to the detector.
3. Ultralytics YOLO runs inference with the configured model artifact.
4. The application displays an annotated image and detected-object count.

## Run locally
```bash
git clone https://github.com/sharau09/AI-Pothole-Detection-System.git
cd AI-Pothole-Detection-System
python -m venv .venv
```
Activate the environment, install dependencies and start the app:
```bash
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000.

## Tech
Python · Flask · Ultralytics YOLO · PyTorch · OpenCV · HTML

## Repository notes
The current repository contains the Flask upload/inference workflow, prediction scripts, training script, templates and model files. Confirm the configured model path and required model artifact before running. The app's actual detection output depends on the model weights and compatible Ultralytics/PyTorch versions.

## Limitations and next steps
This prototype does **not** provide validated damage severity, repair-priority ranking, repair-cost estimation, GPS capture, map integration or official road-condition reports. Add these only after defining labels, collecting representative data and evaluating on a held-out road-damage benchmark. Predictions require human review and are not an official road-safety assessment.

## Author
**Sharau Jagtap** · [GitHub](https://github.com/sharau09)
