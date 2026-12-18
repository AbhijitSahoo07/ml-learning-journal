# Epipolar Lines Computation and Visualization in OpenCV

### Core Concept
In stereo vision, epipolar lines represent the projection of a 3D line of sight from one camera onto another camera's image plane. Computing them reduces 2D stereo correspondence matching to an efficient 1D search problem along conjugate lines.

### Key Mechanism & Intuition
Given matched feature points and the Fundamental Matrix $F$, OpenCV computes epipolar lines via `cv2.computeCorrespondEpilines()`. Mathematically, a point $x$ in image 1 maps to line $l' = Fx$ in image 2 ($x'^T F x = 0$). OpenCV visualizes these lines using `cv2.line()` across the rectified image width.

### Key Takeaway
- Epipolar lines intersect at the epipole; perfect horizontal alignment indicates successful stereo rectification ($y_1 = y_2$).