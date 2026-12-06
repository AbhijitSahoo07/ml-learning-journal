# BRIEF (Binary Robust Independent Elementary Features) Descriptor

### Core Concept
BRIEF is a fast, lightweight feature descriptor that encodes local image patch appearances into compact binary strings. It trades complex gradient calculations for efficient bitwise operations, drastically cutting computational overhead.

### How It Works
After smoothing a detected keypoint patch with a Gaussian filter, BRIEF performs a predefined set of pairwise pixel intensity tests. If the first pixel is brighter than the second, it outputs a `1`; otherwise, it outputs a `0`.

### Key Takeaway
- Stored as binary bitstrings, matching requires only a blazingly fast Hamming distance computation, though it lacks native rotation and scale invariance.