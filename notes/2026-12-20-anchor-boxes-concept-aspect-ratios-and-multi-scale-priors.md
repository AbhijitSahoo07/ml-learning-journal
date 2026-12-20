# Anchor Boxes: Concept, Aspect Ratios, and Multi-Scale Priors

### Core Concept
Anchor boxes are predefined reference bounding boxes of varying shapes and sizes placed across an image to guide object detection models. They simplify complex shape prediction into a constrained regression and classification task.

### Key Mechanism & Intuition
Detectors apply a grid over feature maps, assigning $k$ anchors per cell defined by scale (size) and aspect ratio (e.g., $1:1, 1:2, 2:1$). Multi-scale feature pyramids (e.g., FPN) assign smaller anchors to high-resolution layers and larger anchors to low-resolution layers. Instead of predicting raw coordinates, the network predicts offsets relative to the closest overlapping anchor ($\text{IoU} > \text{threshold}$).

### Key Takeaway
* **Practical rule:** Optimize priors using k-means clustering on the training set (like YOLO) to align anchors with target object geometries.