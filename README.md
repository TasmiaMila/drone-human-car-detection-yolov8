# Drone Human & Car Detection using YOLOv8

## Project Overview

This project implements a drone-based object detection and tracking system using YOLOv8 and the VisDrone dataset.

The system detects:
- Persons
- Cars

The project also includes:
- object counting
- inference visualization
- evaluation metrics
- ByteTrack-based multi-object tracking

---

## Dataset

Dataset Used:
- VisDrone2019 Detection Dataset

Original classes were filtered into:
- person
- car

Dataset structure:
- train
- validation
- test

---

## Model

Model:
- YOLOv8s

Framework:
- PyTorch
- Ultralytics YOLOv8

---

## Features

- Custom YOLOv8 training
- Human detection
- Car detection
- Object counting
- Drone image inference
- Evaluation metrics visualization
- Multi-object tracking using ByteTrack

---

## Training Configuration

| Parameter | Value |
|---|---|
| Epochs | 30 |
| Image Size | 640 |
| Batch Size | 16 |
| Model | YOLOv8s |
| Classes | Person, Car |

---

## Evaluation Results

### Training Curves

![Results](outputs/results.png)

---

### Confusion Matrix

![Confusion Matrix](outputs/confusion_matrix.png)

---

## Sample Predictions

### Prediction 1

![Prediction1](outputs/sample_prediction_1.jpg)

---

### Prediction 2

![Prediction2](outputs/sample_prediction_2.jpg)

---

### Prediction 3

![Prediction3](outputs/sample_prediction_3.jpg)

---

## ByteTrack Multi-Object Tracking

ByteTrack was implemented as a bonus feature for tracking detected objects across video frames.

### Tracking Output Sample

![Tracking](outputs/tracking_frame.jpg)

Tracking output video:
- `outputs/bytetrack_output.mp4`

---

## Project Structure

```bash
drone-human-car-detection-yolov8/
│
├── drone_human_car_detection.ipynb
├── requirements.txt
├── README.md
│
├── outputs/
│   ├── results.png
│   ├── confusion_matrix.png
│   ├── tracking_frame.jpg
│   ├── sample_prediction_1.jpg
│   ├── sample_prediction_2.jpg
│   └── sample_prediction_3.jpg
```

---

## Installation

```bash
pip install -r requirements.txt
```

---

## Run Inference

```python
from ultralytics import YOLO

model = YOLO("best.pt")

results = model("image.jpg")
```

---

## Technologies Used

- Python
- PyTorch
- YOLOv8
- OpenCV
- Matplotlib
- ByteTrack


## Author

Tasmia Mila
