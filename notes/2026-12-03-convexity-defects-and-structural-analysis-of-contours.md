# Convexity Defects and Structural Analysis of Contours

### Core Concept
Convexity defects represent the cavities or indentations between an object's boundary contour and its outer convex hull. Structural contour analysis uses these geometric features to understand and classify complex, non-rigid shapes.

### How It Works
An algorithm identifies the contour's convex hull, then locates local minima where the actual boundary deviates deepest into the hull. Each defect is stored as a tuple: start point, end point, farthest depth point, and distance to the hull.

### Key Takeaway
- Depth and distribution of defects provide robust, rotation-invariant signatures for tasks like hand-gesture recognition and object segmentation.