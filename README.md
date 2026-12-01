# AI Pothole Detection System

A Flask and Ultralytics YOLO prototype that accepts a road image, runs object detection using the committed model, and displays an annotated result with the number of detected objects.

## Implemented workflow
1. Upload a JPG, PNG or WEBP image (maximum 8 MB).
2. Flask validates the filename and stores it with a unique name.
3. Ultralytics YOLO runs inference using `model/best.pt`.
4. The annotated image and detection count are displayed for human review.

## Important limitations
The current application does **not** implement validated damage-severity classification, repair-priority ranking, cost estimation, GPS capture, Google Maps integration, or AI-generated road reports. Those are future enhancements, not current features. Detection quality depends on the training data and model artifact; verify predictions manually. This prototype is not an official road-safety inspection system.

## Tech stack
Python · Flask · Ultralytics YOLO · PyTorch · OpenCV · HTML

## Run locally
```bash
git clone https://github.com/sharau09/AI-Pothole-Detection-System.git
cd AI-Pothole-Detection-System
python -m venv .venv
```

Activate the environment, then install the repository dependencies:
```bash
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000.

## Repository layout
```text
AI-Pothole-Detection-System/
├── app.py
├── model/best.pt
├── templates/
│   ├── index.html
│   └── result.html
├── predict.py
├── predict_details.py
├── train.py
└── requirements.txt
```

## Future work
- Evaluate on a documented, held-out road-damage dataset.
- Add severity estimation only after defining and validating labels.
- Add GPS metadata capture with explicit user permission.
- Generate downloadable reports with traceable evidence.

## Author
**Sharau Jagtap** · [GitHub](https://github.com/sharau09)
