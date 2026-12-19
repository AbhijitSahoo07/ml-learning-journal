# Object Localization versus Object Detection: Problem Formulation

### Core Concept
Object localization identifies the class and coordinates of a *single* prominent object in an image. Object detection generalizes this by classifying and locating *multiple, variable* objects across different categories within the same scene.

### Key Mechanism & Intuition
Localization frames the task as multi-task learning with a fixed-size output: classification via Cross-Entropy and bounding box regression $[b_x, b_y, b_w, b_h]$ via Smooth $L_1$ loss. Detection requires handling an unknown number of instances, formulating the problem as regional proposals or dense grid anchors combined with non-maximum suppression (NMS) to eliminate duplicate predictions.

### Key Takeaway
* **Localization:** Single object, fixed-dimensional regression vector.
* **Detection:** Multiple instances, variable-length output requiring anchor grids or proposal networks.