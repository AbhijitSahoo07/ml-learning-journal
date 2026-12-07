# Optical Flow: Lucas-Kanade Sparse Optical Flow

### Core Concept
Lucas-Kanade is a differential method that estimates the motion of specific feature points (like corners) between consecutive video frames. It provides efficient, sparse motion tracking essential for robotics, video stabilization, and action recognition.

### Key Mechanism & Intuition
It relies on brightness constancy and small motion assumptions. Solving the optical flow equation $I_x u + I_y v + I_t = 0$ is inherently ill-posed (the aperture problem); Lucas-Kanade resolves this by assuming adjacent pixels share identical velocity $(u, v)$. It sets up an overdetermined linear system $A^T A \mathbf{v} = A^T b$, solved via least squares.

### Key Takeaway
* **Trade-off:** Fast and highly accurate for small motions on distinct features, but fails on large displacements without multi-scale image pyramids.