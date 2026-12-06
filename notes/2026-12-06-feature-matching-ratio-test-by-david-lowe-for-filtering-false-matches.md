# Feature Matching: Ratio Test by David Lowe for Filtering False Matches

### Core Concept
Lowe’s Ratio Test filters ambiguous or false feature matches in computer vision by comparing distance ratios. It ensures only distinctive keypoints are paired between different images.

### Key Mechanism & Intuition
For a feature descriptor, find its nearest neighbor ($d_1$) and second-nearest neighbor ($d_2$) in the target image. The match is accepted only if the distance ratio satisfies:
$$\frac{d_1}{d_2} < \text{threshold}$$
Repetitive or incorrect patterns yield similar distances ($d_1 \approx d_2$), while distinct, correct matches create a small ratio. 

### Key Takeaway
* Use a threshold around $0.7 - 0.8$ to reject up to 90% of false matches with minimal true-positive loss.