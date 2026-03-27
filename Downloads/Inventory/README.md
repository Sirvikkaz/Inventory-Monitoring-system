
# 🛒 Inventory Monitoring System

## 📌 Overview
This project detects products on retail shelves and estimates how full the shelf is using computer vision.

## ⚙️ Approach
- Used YOLO for object detection
- Computed shelf occupancy using bounding box area
- Applied heuristic thresholds to classify:
  - Full
  - Low
  - Empty

## 📊 Metrics
- Precision: 0.859
- Recall: 0.789
- mAP@50: 0.865

## 🧠 Key Insight
Detection outputs were converted into a proxy measurement of shelf occupancy rather than direct classification.

## ⚠️ Challenges
- Bounding boxes underestimate true occupied space
- Missed detections affect occupancy calculation
- Visual fullness ≠ computed area
-Threshold-based approach doesn't generalize perfectly across different shelf sizes


## 🚀 Future Improvements
- Use segmentation for better area estimation
- Define shelf regions explicitly
- Improve recall with more data

## 🛠 Tech Stack
- Python
- YOLO (Ultralytics)
- OpenCV

## 📷 Results

### Input
![Input](Test/input.jpg)

### Output
![Output](Test/output.jpg)

