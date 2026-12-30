# Multi-GPU Distributed Data Parallel (DDP) Training for YOLO Models

### Core Concept
Distributed Data Parallel (DDP) speeds up YOLO training by running an identical model replica on each GPU, with each processing a unique slice of the dataset. It scales object detection workloads across multiple devices with minimal overhead.

### How It Works
Each GPU independently performs a forward and backward pass on its local batch to compute gradients. An efficient `All-Reduce` operation then averages these gradients across all GPUs simultaneously before updating the shared model weights.

### Key Takeaway
- DDP eliminates the GPU:0 memory bottleneck seen in DataParallel (DP), drastically cutting YOLO training time.