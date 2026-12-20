# COCO Evaluation Metrics: mAP@50 and mAP@50:95 Explained

### Core Concept
COCO metrics evaluate object detection precision by measuring overlap between predicted and ground-truth bounding boxes. They standardize performance comparisons across varying levels of localization strictness.

### Key Mechanism & Intuition
Metrics rely on **Intersection over Union** ($\text{IoU} = \frac{\text{Area of Overlap}}{\text{Area of Union}}$). **mAP@50** calculates Mean Average Precision at a lenient $\text{IoU} \ge 0.50$. In contrast, **mAP@50:95** (standard COCO mAP) averages mAP across 10 IoU thresholds from $0.50$ to $0.95$ in steps of $0.05$, heavily penalizing loose bounding boxes.

### Key Takeaway
- **mAP@50**: Tests general detection ability (PASCAL VOC standard).
- **mAP@50:95**: Rewards high localization precision; the primary benchmark for modern detectors.