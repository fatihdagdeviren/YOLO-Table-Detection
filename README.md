
# 📄 YOLOv11 Table Detection Model

This repository contains the **YOLOv11 trained model** for **table detection in documents**.  
The model can be used to automatically detect table regions in invoices, reports, PDFs, and scanned documents.

---

## 🚀 Features
- Pre-trained YOLOv11 model for table detection
- Optimized for document analysis tasks
- Ready-to-use for inference

---

## ⚙️ Installation
```bash
# Clone repository
git clone https://github.com/username/yolo11-table-detection.git
cd yolo11-table-detection

# Install dependencies
pip install ultralytics
```

---

## 🔎 Inference Usage
```python
from ultralytics import YOLO

# Load the model
model = YOLO("best.pt")   # Replace with your trained weights

# Run inference on an image
results = model("test_image.jpg")

# Show results
results.show()
```

---

## 📊 Example
- Input: Document with tables  
- Output: Bounding boxes around detected tables  

---

## 📜 License
This model is released under the [MIT License](LICENSE).
