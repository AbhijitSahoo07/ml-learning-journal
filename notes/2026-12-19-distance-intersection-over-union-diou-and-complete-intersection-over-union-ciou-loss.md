# Distance Intersection over Union (DIoU) and Complete Intersection over Union (CIoU) Loss

### Core Concept
DIoU and CIoU are advanced bounding-box regression losses that accelerate convergence and improve localization accuracy over standard IoU. They resolve IoU's gradient vanishing problem when predicted and ground-truth boxes do not overlap.

### Key Mechanism & Intuition
DIoU minimizes the normalized central distance between boxes: $\mathcal{L}_{\text{DIoU}} = 1 - \text{IoU} + \frac{\rho^2(b, b^{gt})}{c^2}$, where $\rho$ is Euclidean distance and $c$ is the enclosing box diagonal. CIoU extends DIoU by adding an aspect ratio consistency penalty ($\alpha v$), capturing overlap, distance, and shape simultaneously.

### Key Takeaway
* **DIoU** drives fast alignment of box centroids.
* **CIoU** provides the most complete geometric supervision; it is the default standard in modern YOLO architectures.