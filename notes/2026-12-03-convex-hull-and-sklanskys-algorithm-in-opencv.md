# Convex Hull and Sklansky's Algorithm in OpenCV

### Core Concept
The convex hull is the smallest convex boundary enclosing a 2D point set, crucial in computer vision for shape analysis, gesture recognition, and object tracking. OpenCV implements Sklansky’s algorithm (`cv2.convexHull`) to compute this boundary efficiently from contour points.

### Key Mechanism & Intuition
Sklansky's algorithm processes radially sorted points using a stack-based scan. It evaluates consecutive triplets $(p_1, p_2, p_3)$ via the cross-product:
$$\text{cross}(v_1, v_2) = (x_2 - x_1)(y_3 - y_1) - (y_2 - y_1)(x_3 - x_1)$$
If the turn is concave, the middle vertex is popped until only strict convex turns remain, yielding an $O(N)$ runtime for simple polygons.

### Key Takeaway
* OpenCV’s `cv2.convexHull` achieves $O(N \log N)$ overall complexity due to pre-sorting contour vertices.
* Paired with `cv2.convexityDefects`, it is the standard technique for hand gesture and contour defect detection.