# Point Cloud Generation from Stereo Depth Maps

### Core Concept
Point cloud generation converts 2D pixel coordinates and stereo-estimated depth into unorganized 3D coordinate sets $(X, Y, Z)$. It bridges 2D computer vision and 3D spatial perception, essential for autonomous driving, robotics, and 3D reconstruction.

### Key Mechanism & Intuition
First, disparity $d$ is computed by matching corresponding pixels between rectified stereo images. Depth is then derived via triangulation: $Z = \frac{f \cdot B}{d}$, where $f$ is focal length and $B$ is baseline. Finally, each pixel $(u, v)$ is back-projected using camera intrinsics $(c_x, c_y)$: 
$X = \frac{(u - c_x) Z}{f}$, $Y = \frac{(v - c_y) Z}{f}$.

### Key Takeaway
- Accurate camera calibration is paramount; small disparities at long ranges amplify depth errors quadratically ($\Delta Z \propto Z^2$).