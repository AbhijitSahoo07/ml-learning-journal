# Multi-Scale Template Matching in OpenCV

### Core Concept
Standard template matching fails when object sizes vary. Multi-scale template matching solves this by iteratively resizing the input image (or template) across multiple scales, ensuring robust object detection despite perspective or distance changes.

### Key Mechanism & Intuition
The algorithm constructs an image pyramid by scaling the source image by a factor $s \in (0, 1]$. At each scale, it applies `cv2.matchTemplate()` using metrics like normalized cross-correlation ($R_{NCC}$). It tracks the global maximum (or minimum) response score across all scales using `cv2.minMaxLoc()`, identifying the optimal bounding box and scale factor.

### Key Takeaway
- **Scale-Invariant Baseline:** Provides cheap, annotation-free detection when deep learning models are overkill.
- **Limitation:** Fails on 3D rotations or significant non-rigid deformations.