# Haar Cascade Classifiers for Face and Object Detection

### Core Concept
Haar Cascade is a classic, fast object detection algorithm primarily used for real-time face detection. It balances speed and accuracy using handcrafted visual features rather than deep neural networks.

### Key Mechanism & Intuition
The model computes pixel differences across adjacent rectangular regions using **Haar-like features**. It computes these features in constant time, $\mathcal{O}(1)$, via the **Integral Image** representation. **AdaBoost** then selects the most discriminative features and arranges them into a hierarchical cascade, rapidly rejecting non-face background regions in early stages to save computation.

### Key Takeaway
- Blazing-fast inference for edge devices, though sensitive to lighting, occlusions, and non-frontal angles compared to modern CNNs.