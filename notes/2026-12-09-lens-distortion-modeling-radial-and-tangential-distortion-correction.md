# Lens Distortion Modeling: Radial and Tangential Distortion Correction

### Core Concept
Lens distortion modeling corrects optical aberrations that warp straight lines in raw images. It is vital in computer vision to ensure geometric consistency before feeding imagery into perception models.

### Key Mechanism & Intuition
Physical lenses introduce two main deviations: **radial distortion** (barrel/pincushion effects from lens curvature, modeled as $\Delta r = k_1 r^3 + k_2 r^5$) and **tangential distortion** (occurring when the lens and sensor are unaligned, modeled with parameters $p_1, p_2$). Brown’s distortion model computes these polynomial offsets to map distorted coordinates $(x_d, y_d)$ back to ideal undistorted positions $(x_u, y_u)$.

### Key Takeaway
* Correcting distortion is a non-negotiable preprocessing step for accurate SLAM, 3D reconstruction, and autonomous driving.