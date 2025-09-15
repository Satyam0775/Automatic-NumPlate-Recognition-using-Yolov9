# 🚀 YOLOv9 + EasyOCR Detection Pipeline  

## 🔎 Overview
This project integrates **YOLOv9 Object Detection** with **EasyOCR** to extract text from detected objects.  
The pipeline runs detection on images, videos, or webcam streams, and then applies OCR on bounding boxes.  

---

## ⚡ Features
- ✅ YOLOv9-based object detection (PyTorch backend).  
- ✅ EasyOCR integration for text recognition inside bounding boxes.  
- ✅ Works with **images, videos, live streams, and screenshots**.  
- ✅ Auto-saving of results (images, videos, labels).  

---

## 📂 Project Structure

├── detect.py # Main detection + OCR script
├── models/ # YOLOv9 model architecture
├── utils/ # Helper functions (data, plotting, general utils)
├── data/ # Dataset configs (e.g., coco.yaml)
└── runs/detect/ # Output results (images, videos, labels)


---

## ⚙️ Installation
```bash
# Clone repository
git clone https://github.com/your-repo/yolov9-ocr.git
cd yolov9-ocr

# Install dependencies
pip install -r requirements.txt

# Install EasyOCR
pip install easyocr

▶️ Usage
Run on an Image
python detect.py --weights runs/train/exp/weights/best.pt --source data/images/sample.jpg --conf-thres 0.25

Run on a Video
python detect.py --weights runs/train/exp/weights/best.pt --source car.mp4 --conf-thres 0.1 --device 0

Run on Webcam
python detect.py --weights runs/train/exp/weights/best.pt --source 0

📖 How It Works

YOLOv9 detects objects in images/videos.

For each bounding box, the image region is cropped.

EasyOCR is applied on the cropped region.

Extracted text is displayed on the bounding box.

🖼️ Example Output

Detected object with OCR text label:

[Car] → License Plate: "MH12AB1234"
