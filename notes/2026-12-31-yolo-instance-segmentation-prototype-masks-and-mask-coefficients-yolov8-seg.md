# YOLO Instance Segmentation: Prototype Masks and Mask Coefficients (YOLOv8-seg)

### Core Concept
YOLOv8-seg extends object detection to real-time instance segmentation by decoupling mask generation from bounding box prediction. This delivers pixel-level accuracy with minimal computational overhead.

### Key Mechanism & Intuition
The model uses a dual-branch architecture inspired by YOLACT. The **Proto-Net** outputs $k$ full-image prototype masks $P \in \mathbb{R}^{k \times H \times W}$ encoding shape bases. Concurrently, the detection head predicts $k$ mask coefficients $C \in \mathbb{R}^{k}$ per instance. The final instance mask $M$ is computed via a fast matrix multiplication followed by a sigmoid: $M = \sigma(C \cdot P)$, then cropped to the predicted bounding box.

### Key Takeaway
- **Linear Combination:** Assembles complex masks cheaply by linearly combining shared prototypes.
- **Real-Time Speed:** Extremely fast for production deployment, trading minor boundary precision for high FPS.