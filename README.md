## 🇹🇳 Automatic License Plate Recognition (ALPR) – Tunisia

Developed an end-to-end **Automatic License Plate Recognition (ALPR)** system designed to detect and recognize Tunisian vehicle license plates using Computer Vision and Deep Learning.

### Key Features
- **Vehicle Detection:** Detects cars, motorcycles, buses, and trucks using YOLO.
- **License Plate Detection:** Implemented and compared YOLO and Faster R-CNN (ResNet50-FPN).
- **Image Enhancement:** Applied CLAHE, bilateral filtering, and other preprocessing techniques to improve image quality.
- **OCR:** Developed a CRNN-based recognition pipeline to extract license plate numbers.
- **Plate Annotation:** Built annotation tools to create ground-truth transcriptions for OCR training.
- **Video Processing:** Integrated detection and recognition into an ALPR application.
- **Web Interface:** Developed a Flask-based interface to run the recognition pipeline.

### Model Evaluation
**YOLO – License Plate Detection**
- Precision: 99.90%
- Recall: 99.30%
- mAP@50: 99.50%
- mAP@50–95: 75.36%
- Inference time: 4.9 ms/image

**Faster R-CNN – License Plate Detection**
- Precision: 100%
- Recall: 97.89%
- mAP@50: 98.94%
- mAP@50–95: 74.36%
- Inference time: 169.90 ms/image

### Technologies
Python • PyTorch • Torchvision • YOLO • Faster R-CNN • CRNN • OpenCV • Flask • NumPy • Pandas

**Focus Areas:** Computer Vision | Object Detection | Deep Learning | OCR | Image Processing | AI Engineering
