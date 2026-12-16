# Checkerboard Corner Detection (cv2.findChessboardCorners) and Grid Refinement

### Core Concept
`cv2.findChessboardCorners` identifies interior grid intersections of a calibration pattern to map 2D image coordinates to known 3D world points. It is foundational for camera calibration, correcting optical distortion, and estimating camera matrices in computer vision.

### Key Mechanism & Intuition
The detector binarizes the image and isolates quad structures to extract initial corners at pixel-level resolution. Because calibration demands high precision, `cv2.cornerSubPix` refines these points iteratively using the gradient orthogonality constraint: 

$$\nabla I(p) \cdot (q - p) = 0$$

for neighbor $p$ around corner $q$, achieving sub-pixel accuracy.

### Key Takeaway
* Always count **internal** corners, not squares (e.g., an $8 \times 8$ board yields a $(7, 7)$ grid).
* Pair with `cv2.cornerSubPix`; sub-pixel refinement is strictly required for accurate 3D-to-2D projection and low reprojection error.