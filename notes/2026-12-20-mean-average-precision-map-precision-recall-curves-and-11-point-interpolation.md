# Mean Average Precision (mAP): Precision-Recall Curves and 11-Point Interpolation

### Core Concept
Mean Average Precision (mAP) evaluates ranked retrieval and object detection models across multiple classes. It summarizes the Precision-Recall (PR) curve into a single metric by averaging precision across varying recall thresholds.

### Key Mechanism & Intuition
The PR curve often zigzags as recall increases. The **11-point interpolation** smooths this by sampling precision at 11 fixed recall levels: $R \in \{0.0, 0.1, \dots, 1.0\}$. For each level $r$, interpolated precision is the maximum precision found for any recall $r' \ge r$:
$AP = \frac{1}{11} \sum_{r} \max_{r' \ge r} P(r')$  
Averaging AP across all classes yields the final mAP.

### Key Takeaway
* Interpolation removes minor ranking noise, rewarding models that sustain high precision at high recall.
* Modern benchmarks (e.g., COCO) favor continuous Area Under Curve (AUC) integration over 11-point sampling.