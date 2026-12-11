# Histogram of Oriented Gradients (HOG) with Linear SVM for Pedestrian Detection

### Core Concept
HOG with Linear SVM is a classic computer vision pipeline that detects pedestrians by capturing structural shape and silhouette cues via localized edge orientations. It revolutionized object detection prior to deep learning by offering fast, illumination-invariant feature extraction.

### Key Mechanism & Intuition
The image is divided into small, connected cells where 1-D histograms of gradient directions ($\theta = \arctan(I_y/I_x)$) are computed, weighted by magnitude. Overlapping block-level $L_2$ normalization is applied to reduce lighting sensitivity. The resulting feature vector feeds into a Linear SVM, which finds the optimal separating hyperplane with maximum margin to classify pedestrian vs. background.

### Key Takeaway
- **Fast and robust:** Computationally efficient via integral histograms and invariant to uniform illumination changes, making it ideal for edge devices.
- **Limitation:** Struggles with heavy occlusions and varied poses compared to modern CNNs.