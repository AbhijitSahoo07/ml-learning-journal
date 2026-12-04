# Image Moments and Hu Moments for Shape Descriptors

### Core Concept
Image moments are weighted averages of pixel intensities that extract structural features (area, centroid, orientation) from shapes. **Hu Moments** transform these into seven distinct values invariant to scale, rotation, and translation, enabling robust shape classification.

### Key Mechanism & Intuition
Raw moments are defined as $M_{pq} = \sum_x \sum_y x^p y^q I(x, y)$. To achieve translation invariance, central moments $\mu_{pq}$ compute coordinates relative to the centroid $(\bar{x}, \bar{y})$. Hu Moments apply non-linear combinations to normalized central moments $\eta_{pq}$, producing seven invariant descriptors insensitive to spatial transformations.

### Key Takeaway
* Ideal for lightweight contour recognition, OCR, and silhouette retrieval without deep learning.
* Sensitive to severe occlusions; log-transforms (e.g., $-\text{sgn}(h_i)\log_{10}|h_i|$) are typically required to stabilize Hu moment scales.