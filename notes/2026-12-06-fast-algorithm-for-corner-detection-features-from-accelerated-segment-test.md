# FAST Algorithm for Corner Detection (Features from Accelerated Segment Test)

### Core Concept
FAST is a computationally efficient feature extraction algorithm designed for real-time computer vision applications like SLAM and tracking. It prioritizes extreme speed over scale invariance by rapidly identifying corner points.

### Key Mechanism & Intuition
For a candidate pixel $p$ with intensity $I_p$, FAST analyzes a Bresenham circle of 16 surrounding pixels. Pixel $p$ is a corner if $n$ contiguous pixels (typically $n=12$ or $9$) are all brighter than $I_p + t$ or all darker than $I_p - t$, where $t$ is a threshold. It optimizes this using a high-speed test checking only cardinal pixels (1, 5, 9, 13) first.

### Key Takeaway
- **High speed, low invariance:** Blazing fast, but not naturally invariant to scale changes or noise without machine-learning-based decision trees and non-maximal suppression.