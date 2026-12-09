# Camera Models: The Pinhole Camera Model and Projection Matrix

### Core Concept
The pinhole camera model mathematically describes how a 3D scene projects onto a 2D image plane through an infinitesimal aperture. The camera projection matrix encapsulates this transformation, mapping real-world coordinates directly to image pixels.

### How It Works
The projection is defined as $x = P X$, where $P$ is a $3 \times 4$ matrix. $P$ combines intrinsic parameters (focal length, optical center) and extrinsic parameters (rotation, translation) using homogeneous coordinates: $P = K [R \mid t]$.

### Key Takeaway
- It reduces complex 3D-to-2D optical geometry into a single, linear matrix multiplication essential for computer vision and 3D reconstruction.