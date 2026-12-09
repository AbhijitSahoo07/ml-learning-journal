# Intrinsic and Extrinsic Camera Parameters

### Core Concept
Camera parameters define the mathematical mapping from 3D world coordinates to 2D image pixels. They are fundamental in computer vision for tasks like 3D reconstruction, robotics, and NeRFs.

### Key Mechanism & Intuition
The transformation pipeline follows $x = K [R \mid t] X$. **Extrinsic parameters** ($[R \mid t]$) define the camera's pose—rotation $R$ and translation $t$—relative to the world frame. **Intrinsic parameters** ($K$) model the camera’s internal geometry, mapping 3D camera coordinates to 2D pixel space via focal lengths ($f_x, f_y$), principal point offsets ($c_x, c_y$), and skew.

### Key Takeaway
- **Extrinsics:** Where the camera is (pose).
- **Intrinsics:** How the camera sees (optics/sensor).