# Frame Differencing and Motion Detection in Video Streams

### Core Concept
Frame differencing is a fundamental computer vision technique that detects motion by comparing pixel intensity variations across consecutive video frames. It serves as an ultra-lightweight preprocessing step for tracking, surveillance, and action recognition pipelines.

### Key Mechanism & Intuition
The algorithm computes the absolute pixel-wise difference between the current frame $I_t$ and a reference frame $I_{t-1}$: 
$$D(x, y) = |I_t(x, y) - I_{t-1}(x, y)|$$
Applying a binary threshold $T$ produces a motion mask where $D(x, y) > T$. Consecutive frame subtraction isolates fast movement, whereas subtracting a rolling background model better captures stationary changes.

### Key Takeaway
* Extremely fast and compute-efficient, but highly vulnerable to dynamic noise (lighting shifts, shadows) and camera motion.