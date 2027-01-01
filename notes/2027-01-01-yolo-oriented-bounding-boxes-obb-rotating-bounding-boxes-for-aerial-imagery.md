# YOLO Oriented Bounding Boxes (OBB): Rotating Bounding Boxes for Aerial Imagery

### Core Concept
YOLO-OBB extends standard object detection by predicting rotated bounding boxes to tightly bound angled objects. It is essential in aerial imagery where standard axis-aligned boxes overlap excessively, introducing background noise.

### Key Mechanism & Intuition
Instead of standard coordinates $(x, y, w, h)$, the model predicts an extra angle parameter $\theta$: $(x, y, w, h, \theta)$. Training uses angle-aware losses, such as Probabilistic IoU or Gaussian Wasserstein Distance, which model rotated boxes as 2D Gaussians to prevent boundary discontinuity issues when angles wrap around.

### Key Takeaway
* Crucial for high-density, arbitrary-orientation remote sensing tasks (e.g., ships, vehicles).
* Eliminates False Positives caused by IoU overlap in tightly packed rotated targets.