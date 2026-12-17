# Camera Pose Estimation using SolvePnP and SolvePnPRansac

### Core Concept
Perspective-n-Point (PnP) estimates a calibrated camera’s 6-DoF pose (rotation $R$ and translation $t$) by matching $n$ known 3D world points to their 2D image projections. It is fundamental for robotics, visual odometry, and AR tracking.

### Key Mechanism & Intuition
The algorithm minimizes the reprojection error: $\sum \|x_i - \pi(K[R|t]X_i)\|^2$, projecting 3D points $X_i$ via intrinsic matrix $K$ onto 2D points $x_i$. While `solvePnP` uses deterministic optimization prone to noise, `solvePnPRansac` iteratively samples minimal point subsets to discard false feature matches (outliers).

### Key Takeaway
* Always use `solvePnPRansac` on real-world imagery; standard `solvePnP` degrades catastrophically with even a few noisy correspondence outliers.