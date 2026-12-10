# The Fundamental Matrix and Eight-Point Algorithm in OpenCV

### Core Concept
The Fundamental Matrix ($F$) encodes epipolar geometry between two uncalibrated stereo views, mapping points in one image to lines in the other. It is vital in computer vision for stereo rectification, 3D reconstruction, and camera motion estimation.

### Key Mechanism & Intuition
For corresponding points $x$ and $x'$, the epipolar constraint is $x'^T F x = 0$. The Eight-Point Algorithm sets up a linear system $Af = 0$ using $\ge 8$ point pairs. Solved via SVD, the estimated matrix is projected to rank-2 ($\det(F)=0$) by zeroing its smallest singular value, enforcing valid epipolar lines.

### Key Takeaway
- Implemented via `cv2.findFundamentalMat(pts1, pts2, cv2.FM_8POINT)`.
- Always normalize coordinates prior to SVD (Hartley's precondition) or use RANSAC to handle real-world outliers.