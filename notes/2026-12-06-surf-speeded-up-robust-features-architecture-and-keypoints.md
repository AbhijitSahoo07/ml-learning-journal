# SURF (Speeded-Up Robust Features) Architecture and Keypoints

### Core Concept
SURF is a computer vision algorithm for detecting and describing local image features efficiently. It acts as a faster, computationally lightweight alternative to SIFT for object recognition and tracking.

### Key Mechanism & Intuition
SURF detects keypoints using an approximation of the Hessian matrix, leveraging integral images to compute box filter convolutions in $\mathcal{O}(1)$ constant time. Scale spaces are analyzed by expanding filter sizes rather than downsampling images. Descriptors encode local orientation and intensity changes using 2D Haar wavelets across sub-regions.

### Key Takeaway
* **Faster than SIFT:** Box filters and integral images drastically boost execution speed while maintaining scale and rotation invariance.
* **Compact Representation:** Uses standard 64-dimensional descriptor vectors, reducing storage and matching latency.