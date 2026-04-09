# AI Traffic Violation Detection System

## Overview
This project presents an AI-powered traffic violation detection system designed to automatically analyze video footage and identify traffic rule violations. The system integrates deep learning-based object detection with optical character recognition (OCR) to detect vehicles, identify violations, and extract license plate information.

---

## Features
- Vehicle detection using YOLOv8
- Traffic violation identification (e.g., red light violation, helmet detection)
- License plate detection
- OCR-based number plate recognition
- Video upload and processing
- Structured output generation (CSV/database)
- Scalable architecture for real-time applications

---

## Technology Stack

### Backend
- Python
- Flask

### Computer Vision and AI
- YOLOv8 (Ultralytics)
- OpenCV
- EasyOCR or Tesseract OCR

### Frontend
- HTML
- CSS

### Data Storage
- CSV / SQLite

---

## Project Structure

AI-Traffic-Violation-Detection-System/
│
├── app.py
├── detect.py
├── ocr.py
├── requirements.txt
├── README.md
│
├── models/
│   ├── license_plate_detector.pt
│   ├── yolov8_person_vehicle.pt
│   ├── yolov8_signals.pt
│   └── yolov8m.pt
│
├── static/
│   ├── uploads/
│   └── detected/
│
├── outputs/
│   ├── annotated_images/
│   ├── annotated_videos/
│   └── evidence/
│
├── logs/
│   └── violations.csv
│
├── templates/
│   ├── index.html
│   └── results.html
│
└── .gitignore

---

## Installation

Clone the repository:

git clone https://github.com/your-username/AI-Traffic-Violation-Detection-System.git
cd AI-Traffic-Violation-Detection-System

Install dependencies:
pip install -r requirements.txt

---

## Usage

Run detection on a video file:
python detect.py --source static/uploads/video.mp4

Run the web application:
python app.py

Access the application at:
http://127.0.0.1:5000/

---

## Workflow

1. Upload video input
2. Perform vehicle detection using YOLOv8
3. Identify traffic violations
4. Detect and extract license plate regions
5. Apply OCR to recognize text
6. Store results in structured format
7. Display results via interface

---

## Output

- Processed video with annotations
- CSV file containing:
  - Vehicle type
  - Violation type
  - License plate number
  - Timestamp

---

## Future Enhancements

- Integration with law enforcement databases
- Real-time CCTV feed processing
- Deployment on cloud platforms (AWS, GCP)
- Mobile application integration
- Advanced analytics dashboard

---

## Author
Guna Teja Kudurupaka  
M.Tech Software Engineering, VIT

---

## License
This project is intended for academic and research purposes.

# AI-Traffic-Violation-Detection-System
