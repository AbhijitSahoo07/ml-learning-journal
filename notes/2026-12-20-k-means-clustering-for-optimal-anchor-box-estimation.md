# K-Means Clustering for Optimal Anchor Box Estimation

### Core Concept
Instead of hand-crafting bounding box priors, modern object detectors (like YOLO) use K-Means clustering on training ground-truth boxes to automatically discover optimal anchor box shapes and scales. 

### Key Mechanism & Intuition
Standard Euclidean distance biases clusters toward larger boxes. Instead, algorithms use an Intersection-over-Union (IoU) distance metric:
$$d(\text{box}, \text{centroid}) = 1 - \text{IoU}(\text{box}, \text{centroid})$$
By minimizing this distance, centroids iteratively align with the dataset's natural aspect ratios and dimensions, maximizing spatial overlap independent of absolute box size.

### Key Takeaway
* **Better Priors:** Data-driven anchors provide a superior starting point for regression heads, accelerating convergence and boosting mAP.