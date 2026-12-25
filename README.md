# Traffic-Sign-Detection-Using-Attention-Based-YOLOv8

Real-time traffic sign detection using an attention-enhanced **YOLOv8** architecture integrated with **Squeeze-and-Excitation (SE)** blocks and **Spatial Attention Mechanisms**. Trained and evaluated on the **German Traffic Sign Detection Benchmark (GTSDB)** dataset to improve detection accuracy for small, distant, and partially occluded traffic signs in Autonomous Driving and ADAS applications.

## Overview
Detecting traffic signs in real-world driving scenes is challenging due to varying object scales, illumination changes, motion blur, and cluttered road backgrounds. Standard single-stage detectors can lose fine-grained details of small signs during downsampling. By embedding channel and spatial attention modules into YOLOv8, the network dynamically highlights critical sign features while suppressing irrelevant background noise.

## Model Architecture
- **Base Detector:** Ultralytics YOLOv8
- **Squeeze-and-Excitation (SE) Blocks:** Models inter-channel dependencies to recalibrate channel-wise feature responses, emphasizing informative feature maps.
- **Spatial Attention Mechanism:** Focuses on *where* informative regions are located in the frame, improving localization for small and partially occluded traffic signs.

## Dataset
- **Dataset:** German Traffic Sign Detection Benchmark (**GTSDB**)
- **Structure:** Annotated road scene images formatted for YOLO object detection (`train`, `val`, and `test` splits with normalized bounding box coordinates).

## Key Features
- **Improved Small-Object Recall:** Attention-guided feature fusion boosts detection precision on distant traffic signs.
- **Real-Time Inference Speed:** Preserves YOLOv8's fast single-stage inference suitable for ADAS deployment.
- **One-Click Colab Execution:** Includes a pre-configured Jupyter notebook (`traffic_sign_detection_yolov8.ipynb`) with an **Open in Colab** badge for immediate training and testing.

## Repository Structure
```text
├── traffic_sign_detection_yolov8.ipynb   # Main Google Colab notebook (setup, training & inference)
└── README.md                             # Project documentation
