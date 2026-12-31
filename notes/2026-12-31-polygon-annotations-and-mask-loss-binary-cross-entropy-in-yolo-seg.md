# Polygon Annotations and Mask Loss (Binary Cross-Entropy) in YOLO-seg

### Core Concept
YOLO-seg uses polygon annotations to define exact object boundaries, training an instance segmentation branch optimized via pixel-wise Binary Cross-Entropy (BCE) loss. This enables precise, real-time pixel-level classification beyond standard bounding boxes.

### Key Mechanism & Intuition
Polygon coordinates are rasterized into ground-truth binary masks. The network predicts low-resolution mask prototypes and instance coefficients to reconstruct final masks. The loss measures pixel prediction error against the rasterized ground truth via:
$\mathcal{L}_{\text{mask}} = -\frac{1}{N}\sum [y_i \log(\hat{y}_i) + (1 - y_i)\log(1 - \hat{y}_i)]$

### Key Takeaway
- Polygon rasterization ensures high-fidelity targets for BCE calculation.
- Mask loss only penalizes pixels within the assigned target region, ignoring irrelevant background.