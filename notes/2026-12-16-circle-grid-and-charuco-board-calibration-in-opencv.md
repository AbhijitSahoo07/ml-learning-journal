# Circle Grid and ChArUco Board Calibration in OpenCV

### Core Concept
Circle Grid and ChArUco calibration are robust computer vision techniques used to estimate camera intrinsics ($K$) and distortion coefficients. They overcome standard checkerboard limitations like occlusion vulnerability and perspective-induced centroid shifts.

### Key Mechanism & Intuition
Circle grids identify asymmetric or symmetric circle centroids, while ChArUco combines ArUco markers with chessboard corners. Detection leverages marker IDs to resolve global corner coordinates even under partial occlusion. OpenCV solves the projection mapping:
$$s\,p = K [R|t] P$$
minimizing the reprojection error via non-linear Levenberg-Marquardt optimization.

### Key Takeaway
* **ChArUco** is the industry standard for wide-angle lenses or occluded fields of view.
* **Circle Grids** offer sub-pixel accuracy unaffected by edge-blur distortions.