# YOLOv10 Architecture: NMS-Free Training with Consistent Dual Assignments

### Core Concept
YOLOv10 eliminates post-processing Non-Maximum Suppression (NMS) via consistent dual label assignments. This removes inference latency bottlenecks while preserving high detection accuracy.

### How It Works
During training, YOLOv10 uses two prediction heads: a one-to-many head for rich supervisory signals and a one-to-one head for unique predictions. By harmonizing their matching metrics, the model learns optimal bipartite matching, allowing the one-to-many head to be safely discarded during inference.

### Key Takeaway
- Achieves low-latency, end-to-end object detection by bypassing NMS entirely without sacrificing predictive performance.