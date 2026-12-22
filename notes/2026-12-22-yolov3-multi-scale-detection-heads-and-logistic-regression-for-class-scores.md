# YOLOv3 Multi-Scale Detection Heads and Logistic Regression for Class Scores

### Core Concept
YOLOv3 enhances object detection accuracy across varied object sizes using multi-scale prediction heads and replaces softmax with independent logistic classifiers to support overlapping, non-mutually exclusive class labels.

### Key Mechanism & Intuition
YOLOv3 makes predictions at three distinct scales (strides 32, 16, 8) by downsampling and using Feature Pyramid Network-style upsampling, allowing finer feature maps to capture tiny objects. For classification, it uses independent logistic regression:
$$P(\text{Class}_i) = \sigma(z_i) = \frac{1}{1 + e^{-z_i}}$$
Trained via binary cross-entropy loss, this avoids the mutual-exclusivity assumption of softmax.

### Key Takeaway
* Multi-scale heads drastically improve small-object detection.
* Logistic outputs allow flexible multi-label classification (e.g., "Person" and "Woman").