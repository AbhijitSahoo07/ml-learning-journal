# Sub-Pixel Corner Refinement (cv2.cornerSubPix)

### Core Concept
`cv2.cornerSubPix` refines initial, discrete corner detections to sub-pixel floating-point accuracy. It is critical for camera calibration, 3D reconstruction, and visual SLAM, where sub-pixel precision directly dictates geometric mapping quality.

### Key Mechanism & Intuition
The algorithm iteratively shifts an initial corner $q$ to a refined point $q^*$ within a local search window. It exploits the orthogonality between the image gradient vector $\nabla I(p)$ at neighbor $p$ and the displacement vector $(p - q^*)$:
$$\nabla I(p)^T (p - q^*) = 0$$
Solving this system over the window yields the true sub-pixel corner center.

### Key Takeaway
- Essential post-processing step for Harris or Shi-Tomasi detectors when millimeter-level precision is required.
- Requires well-tuned termination criteria (`max_iter`, `epsilon`) to prevent infinite convergence loops.