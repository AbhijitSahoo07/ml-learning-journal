# OpenCV Performance Optimization: cv2.useOptimized and cv2.setNumThreads

### Core Concept
`cv2.useOptimized()` and `cv2.setNumThreads()` control low-level hardware acceleration in OpenCV. They prevent data preprocessing bottlenecks that starve deep learning training pipelines and real-time inference engines.

### Key Mechanism & Intuition
`cv2.useOptimized()` toggles hardware-specific instructions like SSE, AVX, or NEON, accelerating matrix operations via SIMD vectorization. `cv2.setNumThreads(n)` sets the thread pool size for internal parallel primitives. Setting $n > 1$ parallelizes heavy operations across CPU cores, but set $n=1$ when using PyTorch/TensorFlow multi-worker `DataLoader` instances to eliminate thread-contention overhead.

### Key Takeaway
* Enable optimizations by default (`cv2.setUseOptimized(True)`).
* Set `cv2.setNumThreads(0)` or `1` inside multi-process data loaders to prevent CPU thrashing.