# Corner Detection: Harris Corner Detector

### Core Concept
The Harris Corner Detector is a computer vision algorithm that identifies interest points (corners) where image intensity shifts drastically in multiple directions. It provides robust feature extraction for image alignment, tracking, and 3D reconstruction.

### Key Mechanism & Intuition
It slides a small window across an image, measuring intensity variation. This change is approximated by the structure tensor $M$, composed of image gradients ($I_x, I_y$). A corner response score, $R = \det(M) - k(\text{trace}(M))^2$, evaluates eigenvalues of $M$; large positive $R$ values indicate corners, negative values indicate edges, and values near zero represent flat regions.

### Key Takeaway
* **Invariant to rotation, translation, and illumination shifts**, but highly sensitive to scale changes (use SIFT for scale invariance).