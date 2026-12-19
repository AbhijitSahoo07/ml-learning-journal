# Generalized Intersection over Union (GIoU) Loss

### Core Concept
Generalized Intersection over Union (GIoU) Loss is a bounding box regression metric that solves standard IoU's gradient vanishing problem when predicted and ground-truth boxes do not overlap.

### Key Mechanism & Intuition
Standard IoU outputs zero for non-overlapping boxes, providing zero gradient. GIoU addresses this by finding the smallest enclosing convex box $C$ containing both boxes $A$ and $B$. It computes $\text{GIoU} = \text{IoU} - \frac{|C \setminus (A \cup B)|}{|C|}$, penalizing the empty space between them. The loss is simply $\mathcal{L}_{\text{GIoU}} = 1 - \text{GIoU}$.

### Key Takeaway
* **Provides continuous gradients:** Drives non-overlapping boxes toward each other, drastically improving convergence in object detection models like YOLO.