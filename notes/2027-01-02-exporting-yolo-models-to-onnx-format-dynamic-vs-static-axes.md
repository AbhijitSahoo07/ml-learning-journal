# Exporting YOLO Models to ONNX Format: Dynamic vs Static Axes

### Core Concept
Exporting YOLO to ONNX creates a framework-agnostic computation graph for deployment. Choosing between static and dynamic axes determines whether input and output tensor dimensions are strictly fixed or flexible at runtime.

### Key Mechanism & Intuition
Static exports fix tensor shapes like $[B, C, H, W]$ (e.g., $[1, 3, 640, 640]$), enabling inference engines (like TensorRT) to aggressively optimize memory allocation and kernel selection. Dynamic axes mark dimensions—typically batch size $B$ or spatial resolutions $H, W$—as variable strings, trading minor latency gains for the flexibility to handle varied image sizes and batching without model reloading.

### Key Takeaway
- **Static:** Maximizes hardware throughput for dedicated edge devices.
- **Dynamic:** Best for cloud APIs processing variable batch sizes and resolutions.