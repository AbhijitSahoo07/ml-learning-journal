# Image Smoothing: Bilateral Filtering for Edge-Preserving Smoothing

### Core Concept
Bilateral filtering is a non-linear technique that smooths images to reduce noise while preserving sharp boundaries. It prevents feature blurring in computer vision pipelines, unlike standard Gaussian smoothing.

### Key Mechanism & Intuition
It replaces each pixel with a weighted average of nearby pixels using two Gaussian kernels:
1. **Spatial kernel ($g_s$):** Weights nearby pixels higher based on geometric distance.
2. **Range kernel ($g_r$):** Weights pixels based on photometric similarity ($|I(x) - I(y)|$).

Edges are preserved because pixels across a boundary have large intensity differences, driving their range weight toward zero.

### Key Takeaway
* **Edge-aware:** Removes noise without degrading critical object boundaries.
* **Cost:** Computationally expensive ($O(\sigma_s^2)$ per pixel); often replaced by guided filters in real-time tasks.