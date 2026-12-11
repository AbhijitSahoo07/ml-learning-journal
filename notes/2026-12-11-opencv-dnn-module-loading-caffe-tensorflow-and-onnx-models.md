# OpenCV DNN Module: Loading Caffe, TensorFlow, and ONNX Models

### Core Concept
The OpenCV DNN module enables high-performance inference for pre-trained deep learning models without needing heavy frameworks like PyTorch or TensorFlow installed. It provides native loaders for diverse architectures across Caffe, TensorFlow, and ONNX formats.

### How It Works
Framework-specific functions like `cv2.dnn.readNetFromCaffe()`, `readNetFromTensorflow()`, or the universal `cv2.dnn.readNetFromONNX()` parse weights and network topologies into an optimized internal graph. Input images are preprocessed into 4D tensors using `cv2.dnn.blobFromImage()` before executing forward passes.

### Key Takeaway
- Prefer ONNX models for broader compatibility and use Intel OpenVINO targets for maximum CPU/GPU acceleration.