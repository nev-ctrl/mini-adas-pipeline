# 🚗 Mini-ADAS Pipeline — Lane Detection + Vehicle Detection

> **Author:** Neveta Vinod  
> **Institution:** Kumaraguru College of Technology (KCT), Coimbatore  
> **Branch:** B.Tech CSE (Honours in Cybersecurity) — 2023–2027  
> **Built for:** Software-Defined Vehicle & AI Platforms domain (ADAS/CCS)

---

## What This Project Does

This project implements a **Mini Advanced Driver Assistance System (ADAS)** pipeline that processes dashcam footage and simultaneously:

- Detects and highlights **lane markings** on the road using computer vision
- Detects and labels **surrounding vehicles** using a deep learning model (YOLOv8)

This directly replicates the core perception layer of real-world ADAS systems used in connected and software-defined vehicles.

---

## Output

| Original | Mini-ADAS Output |
|----------|-----------------|
| Raw dashcam image | Green lane lines + vehicle bounding boxes with confidence scores |

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| OpenCV | Image processing, edge detection, Hough Transform |
| NumPy | Array and matrix operations on image frames |
| YOLOv8 (ultralytics) | Pretrained deep learning model for vehicle detection |
| Matplotlib | Visualisation and output rendering |
| Google Colab | Cloud-based notebook environment (no GPU required) |

---

## How It Works — Pipeline Breakdown

### Phase 1: Lane Detection

```
Raw Frame
   │
   ▼
Grayscale Conversion       ← reduces 3 channels to 1, simplifies processing
   │
   ▼
Gaussian Blur              ← smooths noise so small irrelevant edges are ignored
   │
   ▼
Canny Edge Detection       ← finds strong edges like lane markings
   │
   ▼
Region of Interest Mask    ← ignores sky, trees — focuses only on road triangle
   │
   ▼
Hough Line Transform       ← mathematically identifies straight lines from edges
   │
   ▼
Lane Averaging             ← merges multiple segments into 2 solid lane lines
   │
   ▼
Overlay on Original Frame  ← blends green lane lines onto the original image
```

### Phase 2: Vehicle Detection

```
Road Image
   │
   ▼
YOLOv8n (pretrained)       ← nano model, ~6MB, runs on CPU
   │
   ▼
Bounding Box Output        ← draws boxes around detected vehicles with confidence scores
   │
   ▼
Combined with Lane Output  ← both overlaid on the same frame
```

---

## Key Concepts Used

**Canny Edge Detection** — An algorithm that finds boundaries in an image by looking for sharp changes in pixel intensity. Lane markings are bright on dark roads, making them easy to detect.

**Hough Transform** — A mathematical technique that converts detected edge points into line equations, allowing us to find straight lines even when they're broken or partially visible.

**Region of Interest (ROI)** — A triangular mask that tells the algorithm to only look at the bottom portion of the frame where lanes actually are, ignoring the sky and surroundings.

**YOLOv8 (You Only Look Once)** — A state-of-the-art real-time object detection model. The "nano" version (yolov8n) is optimised for speed and runs efficiently even without a GPU.

**Confidence Score** — The number next to each detection box (e.g. `car 0.85`) represents how confident the model is that the detected object is actually a car. Higher = more certain.

---

## How to Run

### Option 1 — Google Colab (Recommended, no setup needed)
1. Open Google Colab: [colab.research.google.com](https://colab.research.google.com)
2. Create a new notebook
3. Copy and run the cells from `mini_adas.py` in order

### Option 2 — Local Setup
```bash
pip install opencv-python numpy matplotlib ultralytics
python mini_adas.py
```

---

## Files in This Repository

```
mini-adas-pipeline/
│
├── mini_adas.py              # Complete pipeline code
├── README.md                 # This file
├── outputs/
│   ├── mini_adas_complete.png    # Final output — lanes + vehicles
│   ├── real_road_lanes.png       # Lane detection only
│   └── yolo_detection.png        # Vehicle detection only
```

---

## Relevance to Automotive AI

This project maps directly to real ADAS functions:

| This Project | Real ADAS Equivalent |
|-------------|---------------------|
| Canny + Hough lane detection | Lane Departure Warning (LDW) |
| YOLOv8 vehicle detection | Forward Collision Warning (FCW) |
| Combined pipeline on dashcam | Perception layer of L2 ADAS systems |
| Region of Interest masking | Camera calibration and FOV tuning |

---

## What I Learned

- How images are represented as NumPy arrays (height × width × 3 channels)
- How edge detection algorithms work at a pixel level
- How pretrained deep learning models can be deployed without training from scratch
- How real ADAS cameras process frames to understand the driving environment
- The difference between classical computer vision (Hough) and deep learning (YOLO) approaches

---

## Future Improvements

- [ ] Run pipeline on full dashcam video (frame by frame)
- [ ] Add pedestrian and two-wheeler detection (relevant for Indian roads)
- [ ] Add lane departure warning alert when vehicle crosses lane boundary
- [ ] Explore deployment on edge hardware (Raspberry Pi / Jetson Nano)
- [ ] Integrate with vehicle cybersecurity layer (ISO/SAE 21434 compliance)

---

## References

- [Udacity Self-Driving Car Dataset](https://github.com/udacity/CarND-LaneLines-P1) — test images used
- [Ultralytics YOLOv8 Documentation](https://docs.ultralytics.com)
- [OpenCV Documentation](https://docs.opencv.org)
- SAE International — Levels of Driving Automation (J3016)
