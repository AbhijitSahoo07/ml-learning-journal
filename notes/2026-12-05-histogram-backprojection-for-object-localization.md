# Histogram Backprojection for Object Localization

### Core Concept
Histogram Backprojection is a computer vision technique that localizes a target object within an image by matching pixel color distributions against a known reference model. It is essential for efficient tracking and preliminary object segmentation without deep learning overhead.

### Key Mechanism & Intuition
The algorithm computes normalized color histograms for both the target model ($M$) and the input image ($I$). It creates a ratio histogram $R = \min(M/I, 1)$ and replaces each input pixel's value with its corresponding probability in $R$. The resulting 2D probability map highlights regions likely containing the target.

### Key Takeaway
* Extremely fast, color-based feature localization, but highly sensitive to illumination changes.
* Frequently paired with the CamShift or MeanShift algorithms to achieve real-time object tracking.