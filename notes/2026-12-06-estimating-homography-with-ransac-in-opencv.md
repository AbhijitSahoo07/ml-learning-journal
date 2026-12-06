# Estimating Homography with RANSAC in OpenCV

### Core Concept
Homography estimation maps points between two planar surfaces using a $3 \times 3$ transformation matrix, $x' \sim Hx$. Combining it with RANSAC robustly handles mismatched feature pairs in computer vision pipelines like image stitching and object tracking.

### Key Mechanism & Intuition
RANSAC iteratively selects minimal random subsets of four matched keypoints to compute candidate $H$ matrices. It projects the remaining points ($Hx$) and counts "inliers" whose reprojection error falls below a distance threshold $\epsilon$. OpenCV’s `cv2.findHomography(src, dst, cv2.RANSAC)` returns the $H$ maximizing this inlier consensus.

### Key Takeaway
* RANSAC provides noise immunity: simple least-squares fails with outliers, but RANSAC guarantees a clean planar alignment.