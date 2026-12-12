# OpenCV DNN Module: GPU Acceleration with CUDA and cuDNN backend

### Core Concept
OpenCV's DNN module allows real-time neural network inference using pretrained models. Enabling NVIDIA CUDA and cuDNN backends offloads tensor operations to the GPU, dramatically reducing inference latency for computer vision pipelines.

### Key Mechanism & Intuition
By invoking `net.setPreferableBackend(DNN_BACKEND_CUDA)` and `net.setPreferableTarget(DNN_TARGET_CUDA)`, the execution graph is mapped onto GPU hardware. Highly parallel matrix multiplications (GEMM) and spatial convolutions $\mathbf{Y} = \mathbf{X} \ast \mathbf{W}$ execute concurrently across thousands of CUDA cores, bypassing CPU bottlenecks.

### Key Takeaway
- Essential for production edge inference: yields a 5–10x speedup over CPU execution with just two lines of code.