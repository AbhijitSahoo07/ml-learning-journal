# Background Subtraction: MOG2 (Mixture of Gaussians) Algorithm

### Core Concept
MOG2 is a computer vision algorithm used for foreground detection in video streams by modeling static scenes. It is essential for object tracking and surveillance as it robustly isolates moving objects from dynamic backgrounds.

### Key Mechanism & Intuition
MOG2 models each pixel's color values over time using a mixture of $K$ adaptive Gaussians: $P(x) = \sum_{i=1}^K w_i \mathcal{N}(x; \mu_i, \Sigma_i)$. Unlike standard GMM, MOG2 dynamically selects the optimal number of Gaussians ($K$) per pixel, efficiently handling lighting variations, repetitive motions (like swaying trees), and shadow detection.

### Key Takeaway
* **Adaptive & Robust:** Dynamically adjusts $K$ per pixel and includes built-in shadow detection, making it superior to baseline MOG.