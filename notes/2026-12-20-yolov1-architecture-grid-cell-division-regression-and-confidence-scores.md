# YOLOv1 Architecture: Grid Cell Division, Regression, and Confidence Scores

### Core Concept
YOLOv1 reframes object detection as a single regression problem, directly predicting bounding boxes and class probabilities from full images in one forward pass. This unified design enables real-time inference speeds.

### Key Mechanism & Intuition
The image is split into an $S \times S$ grid. If an object's center falls inside a cell, that cell detects it by predicting $B$ bounding boxes, each with coordinates $(x, y, w, h)$ and a confidence score: $\text{Pr}(\text{Object}) \times \text{IoU}_{\text{pred}}^{\text{truth}}$. Simultaneously, cells predict conditional class probabilities $\text{Pr}(\text{Class}_i | \text{Object})$.

### Key Takeaway
- Treats detection as end-to-end regression rather than a two-stage classification-plus-region pipeline.
- Struggles with small, clustered objects due to spatial grid limits.