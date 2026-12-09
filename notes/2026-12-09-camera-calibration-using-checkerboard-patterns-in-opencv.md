# Camera Calibration using Checkerboard Patterns in OpenCV

### Core Concept
Camera calibration estimates a camera’s intrinsic parameters, extrinsic poses, and lens distortion to reconstruct 3D environments accurately from 2D images. It is vital in computer vision for removing distortion in tasks like 3D reconstruction and autonomous driving.

### Key Mechanism & Intuition
OpenCV detects known 3D planar grid intersections on a physical checkerboard using `findChessboardCorners()`. By mapping these 3D object points to observed 2D image coordinates across multiple angles, `calibrateCamera()` solves the pinhole camera projection equation:
$$s \mathbf{p} = \mathbf{K} [\mathbf{R} | \mathbf{t}] \mathbf{P}$$
where $\mathbf{K}$ captures focal length and optical center, while optimizing radial and tangential distortion coefficients.

### Key Takeaway
- Accurate calibration depends on capturing diverse, tilted checkerboard views covering the camera frame's edges to best model radial lens curvature.