# Bounding Box Parameterizations: XYXY, XYWH, and Normalized Coordinates

### Core Concept
Bounding box parameterizations mathematically define object locations in images. Standardizing these formats is critical for aligning loss functions, model architectures, and annotations in object detection tasks.

### Key Mechanism & Intuition
* **XYXY:** Directly specifies corners $[x_{min}, y_{min}, x_{max}, y_{max}]$, common in Pascal VOC.
* **XYWH:** Represents boxes as center $[x_c, y_c]$ or top-left $[x_{min}, y_{min}]$ plus width and height $[w, h]$, standard in COCO and YOLO.
* **Normalization:** Scales pixel values to $[0, 1]$ by dividing $x, w$ by image width $W$ and $y, h$ by height $H$, ensuring scale-invariance across varying input resolutions.

### Key Takeaway
* Format mismatch (e.g., passing XYXY to an XYWH loss) silently degrades model performance. Always verify whether coordinates are absolute or normalized $[0, 1]$.