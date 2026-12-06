# Feature Matching: Brute-Force Matcher with Hamming and L2 Distance

### Core Concept
A Brute-Force (BF) Matcher pairs local image features across views by exhaustively comparing every descriptor in one set to all descriptors in another. It ensures globally optimal pairwise correspondence, forming the backbone of visual tracking and 3D reconstruction.

### Key Mechanism & Intuition
The matcher calculates distance metrics to find the nearest neighbor:
* **L2 Distance (Euclidean):** Computes $d = \sqrt{\sum (u_i - v_i)^2}$ for floating-point descriptors like SIFT/SURF.
* **Hamming Distance:** Counts bitwise differences via XOR ($\sum u_i \oplus v_i$) for binary descriptors like ORB/BRIEF, executing significantly faster via hardware popcount.

### Key Takeaway
* Pair SIFT with L2 distance; pair binary descriptors (ORB) with Hamming distance for optimal compute efficiency.