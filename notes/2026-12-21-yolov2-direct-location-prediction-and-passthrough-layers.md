# YOLOv2: Direct Location Prediction and Passthrough Layers

### Core Concept
YOLOv2 introduced direct location prediction and passthrough layers to stabilize anchor box regression and preserve fine-grained spatial details for small object detection.

### Key Mechanism & Intuition
Instead of unconstrained offsets, YOLOv2 constrains box center predictions to the grid cell using a sigmoid function: $b_x = \sigma(t_x) + c_x$, preventing training instability. To aid multi-scale detection, the passthrough (reorg) layer stacks higher-resolution earlier features into adjacent channels ($26 \times 26 \times 512 \rightarrow 13 \times 13 \times 2048$) before concatenating them with deeper feature maps.

### Key Takeaway
- **Direct location prediction** bounds offsets via $\sigma$, boosting training stability.
- **Passthrough layers** bring low-level, high-resolution spatial contexts to deeper layers.