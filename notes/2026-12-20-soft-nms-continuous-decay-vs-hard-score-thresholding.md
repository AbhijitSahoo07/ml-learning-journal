# Soft-NMS: Continuous Decay vs Hard Score Thresholding

### Core Concept
Standard Non-Maximum Suppression (NMS) forces overlapping bounding boxes to zero, accidentally erasing true occluded objects. Soft-NMS instead dynamically decays detection scores based on overlap, preserving dense object detections.

### Key Mechanism & Intuition
Hard NMS applies a step function: if $\text{IoU}(M, b_i) \ge N_t$, the score becomes $0$. Soft-NMS replaces this with a continuous penalty. Overlapping boxes decay linearly or via a Gaussian function: $s_i = s_i e^{-\frac{\text{IoU}(M, b_i)^2}{\sigma}}$. Highly overlapping boxes are suppressed gradually rather than instantly discarded.

### Key Takeaway
- **Drop-in upgrade:** Boosts recall in crowded scenes (e.g., pedestrian detection) without requiring model retraining.