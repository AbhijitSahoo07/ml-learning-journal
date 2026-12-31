# Mixed Precision Training (FP16 / AMP) for Accelerated YOLO Training

### Core Concept
Mixed precision combines 16-bit (FP16) and 32-bit (FP32) floating-point types during training. It drastically accelerates YOLO object detectors while slashing GPU memory usage without sacrificing detection accuracy.

### How It Works
Automatic Mixed Precision (AMP) executes computationally heavy operations, like convolutions, in fast FP16. Crucially, it retains a master copy of model weights in FP32 and scales the loss to prevent underflow during backpropagation.

### Key Takeaway
- Cuts YOLO training time nearly in half and doubles available batch sizes on modern Tensor Core GPUs with a single flag.