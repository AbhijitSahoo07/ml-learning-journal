# Undistortion and Rectification of Camera Images

### Core Concept
Undistortion and rectification transform raw camera frames into ideal pinhole projections. They eliminate lens warping and align stereo image pairs, which is vital for accurate spatial perception, depth estimation, and 3D computer vision.

### Key Mechanism & Intuition
* **Undistortion** corrects radial ($r^2, r^4$) and tangential lens curvature using polynomial coefficients to ensure straight world lines project as straight lines.
* **Rectification** warps stereo pairs onto a common image plane via homographies, making epipolar lines parallel and horizontal. The depth formula then simplifies to $Z = \frac{f \cdot B}{d}$ (focal length $f$, baseline $B$, disparity $d$).

### Key Takeaway
* Always undistort before training neural networks on geometric tasks (e.g., SLAM, optical flow).
* Rectification accelerates stereo correspondence by reducing a 2D feature search to 1D horizontal scans.