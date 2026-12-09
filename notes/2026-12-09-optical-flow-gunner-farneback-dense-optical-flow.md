# Optical Flow: Gunnar Farneback Dense Optical Flow

### Core Concept
Farneback’s algorithm computes dense optical flow, tracking the apparent motion of *every* pixel between consecutive video frames. It provides a complete 2D motion vector field, essential for action recognition, video stabilization, and autonomous navigation.

### Key Mechanism & Intuition
The algorithm approximates each pixel’s local neighborhood across frames using quadratic polynomials: $f(x) \sim x^T A x + b^T x + c$. By equating coefficients of transformed neighborhoods under a spatial displacement $d$, it analytically solves for pixel velocity. It uses multi-scale Gaussian image pyramids to capture large displacements without losing fine, sub-pixel motion details.

### Key Takeaway
- Unlike sparse methods (Lucas-Kanade), it calculates motion for all pixels, trading computational speed for full spatial coverage.
- Highly sensitive to illumination changes and aperture problems; standard choice via OpenCV’s `calcOpticalFlowFarneback`.