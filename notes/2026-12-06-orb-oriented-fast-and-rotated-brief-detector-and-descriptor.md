# ORB (Oriented FAST and Rotated BRIEF) Detector and Descriptor

### Core Concept
ORB is a fast, robust, and open-source visual feature detector and binary descriptor. It provides an efficient, patent-free alternative to SIFT and SURF for real-time computer vision tasks like SLAM and image matching.

### Key Mechanism & Intuition
ORB detects keypoints using an image pyramid-modified **FAST** algorithm and computes orientation via the intensity centroid: $\theta = \text{atan2}(m_{01}, m_{00})$. It then uses **rBRIEF**, steering binary comparison test pairs according to $\theta$ to achieve rotation invariance while maximizing feature variance through machine learning-based pair selection.

### Key Takeaway
- **Fast & Efficient:** Uses binary strings matched via Hamming distance, ideal for real-time mobile and embedded robotics.