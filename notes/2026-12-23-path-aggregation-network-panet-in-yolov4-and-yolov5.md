# Path Aggregation Network (PANet) in YOLOv4 and YOLOv5

### Core Concept
PANet serves as the feature aggregator ("neck") in YOLOv4 and YOLOv5, boosting multi-scale object detection by enhancing spatial and semantic information flow across network layers.

### Key Mechanism & Intuition
While a standard Feature Pyramid Network (FPN) routes rich semantic features top-down, PANet appends an additional bottom-up path. This creates a shortcut for low-level localization cues to reach higher layers directly via strided convolutions and concatenation ($x_{l} = [f(x_{l-1}), y_l]$). This bidirectional flow preserves critical edge and boundary details for precise bounding-box predictions.

### Key Takeaway
* **Bidirectional Fusion:** Shortens the information path between low-level spatial and high-level semantic features, significantly improving small-object detection.