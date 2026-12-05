# Corner Detection: Shi-Tomasi Corner Detector (Good Features to Track)

### Core Concept
The Shi-Tomasi corner detector is an enhancement of the Harris detector designed to identify optimal, stable image features for tracking. It serves as a foundational extraction step for algorithms like Lucas-Kanade optical flow.

### Key Mechanism & Intuition
It computes the structure tensor matrix $M$ from local image gradients. Instead of Harris's complex response function, Shi-Tomasi evaluates the corner quality score directly as:
$$R = \min(\lambda_1, \lambda_2)$$
If the smaller eigenvalue exceeds a threshold, both directions exhibit strong gradient changes, confirming a robust corner.

### Key Takeaway
- **Simpler & Better:** Directly thresholding $\min(\lambda_1, \lambda_2)$ yields more reliable tracking points than Harris.
- **Go-to Choice:** OpenCV's `goodFeaturesToTrack` implements this method natively.