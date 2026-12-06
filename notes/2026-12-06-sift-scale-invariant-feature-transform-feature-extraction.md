# SIFT (Scale-Invariant Feature Transform) Feature Extraction

### Core Concept
SIFT is a computer vision algorithm that detects and describes local features invariant to scale, rotation, illumination, and affine transformations. It enables robust object recognition and image matching across drastically varying viewpoints.

### Key Mechanism & Intuition
SIFT identifies potential keypoints as extrema across multiple scales using the Difference-of-Gaussians:
$$D(x, y, \sigma) = (G(x, y, k\sigma) - G(x, y, \sigma)) * I(x, y)$$
It filters low-contrast points, assigns dominant gradient orientations to achieve rotation invariance, and extracts a 128-dimensional vector summarizing localized gradient distributions.

### Key Takeaway
* **Robust, yet costly:** Highly reliable for feature matching, but computationally heavy; modern pipelines often prefer ORB or learned embeddings (e.g., SuperPoint).