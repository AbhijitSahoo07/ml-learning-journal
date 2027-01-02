# Kalman Filtering and Hungarian Algorithm in YOLO Tracking Pipelines

### Core Concept
In tracking-by-detection (e.g., SORT/DeepSORT), YOLO detects objects frame-by-frame, while the Kalman Filter and Hungarian Algorithm link these detections into continuous, persistent identities across time.

### Key Mechanism & Intuition
The **Kalman Filter** estimates a track's future bounding-box state ($x = [u, v, s, r, \dot{u}, \dot{v}, \dot{s}]^T$) using linear dynamics, smoothing noisy observations. Next, the **Hungarian Algorithm** performs optimal bipartite matching between predicted locations and new YOLO detections by minimizing a global cost matrix based on Intersection over Union ($1 - \text{IoU}$) or visual feature distance.

### Key Takeaway
- **Kalman predicts motion; Hungarian resolves association.** Together, they enable real-time tracking with minimal computational overhead.