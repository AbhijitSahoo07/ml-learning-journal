# Background Subtraction: KNN (K-Nearest Neighbors) Background Subtractor

### Core Concept
The KNN Background Subtractor is a computer vision algorithm that segments moving foreground objects from static backgrounds in video sequences. It models background dynamics without assuming parametric color distributions, making it robust to complex scenes.

### Key Mechanism & Intuition
Each pixel maintains a historical buffer of its past $N$ values. When a new pixel $x_t$ arrives, the algorithm computes Euclidean distances to these samples. If at least $k$ neighbors satisfy $\|x_t - x_i\| < R$ (for a threshold radius $R$), $x_t$ is classified as background; otherwise, it is foreground.

### Key Takeaway
- **Advantage:** Outperforms Gaussian Mixture Models (GMM) in scenes with varying illumination, shadows, and repetitive motions (e.g., rustling leaves).