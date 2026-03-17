# YOLOv8 Instance Segmentation — COCO Dataset

**File:** `Ultralytics assignment using yolov8.ipynb`

## Overview
Instance segmentation on a COCO dataset subset using YOLOv8n-seg (nano segmentation model) targeting 4 object classes.

## Key Details
- **Model:** YOLOv8n-seg (Ultralytics)
- **Dataset:** COCO subset
- **Target Classes:** Person, Car, Cake, Dog
- **Training:** 20 epochs on CPU
- **Framework:** Ultralytics

## Approach
1. Set up COCO dataset with filtered annotations for 4 classes
2. Configure YOLOv8n-seg for instance segmentation
3. Train model for 20 epochs
4. Visualize predicted segmentation masks on test images

## Output
Segmentation masks overlaid on images identifying and delineating each instance of the 4 target classes.
