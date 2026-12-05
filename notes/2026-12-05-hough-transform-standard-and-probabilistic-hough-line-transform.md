# Hough Transform: Standard and Probabilistic Hough Line Transform

### Core Concept
The Hough Transform is a computer vision feature extraction technique used to detect geometric shapes, particularly straight lines, in binary edge images. It matters for lane detection, document alignment, and structural recognition tasks.

### Key Mechanism & Intuition
It maps edge pixels into polar parameter space using $\rho = x \cos \theta + y \sin \theta$, where points become sinusoidal curves. Intersecting curves indicate collinear points via an accumulator grid (voting space). The **Probabilistic Hough Transform (PHT)** optimizes this by sampling a random subset of edge points to output line segments with explicit start and end coordinates.

### Key Takeaway
- **Standard**: High accuracy, outputs infinite lines, computationally heavy.
- **Probabilistic**: Much faster, returns distinct bounded segments, standard in real-time pipelines.