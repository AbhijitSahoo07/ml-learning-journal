# Intersection over Union (IoU): Mathematical Formulation and Properties

### Core Concept
Intersection over Union (IoU), or the Jaccard Index, quantifies the spatial overlap between a predicted bounding box and a ground-truth box. It is the standard evaluation metric for object detection and segmentation tasks.

### Key Mechanism & Intuition
IoU measures the ratio of the shared area to the total combined area:
$$\text{IoU} = \frac{|A \cap B|}{|A \cup B|} = \frac{|A \cap B|}{|A| + |B| - |A \cap B|}$$
It is scale-invariant and bounded: $\text{IoU} \in [0, 1]$, where $0$ indicates no overlap and $1$ signifies a perfect match. 

### Key Takeaway
* An $\text{IoU} \ge 0.5$ typically defines a True Positive detection in benchmarks like PASCAL VOC and COCO.