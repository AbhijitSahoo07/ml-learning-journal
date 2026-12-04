# Point Polygon Test in OpenCV

### Core Concept
The Point Polygon Test (`cv2.pointPolygonTest`) determines whether a 2D point lies inside, outside, or on the boundary of a contour. It is essential in computer vision pipelines for region-of-interest (ROI) filtering, spatial tracking, and object localization.

### Key Mechanism & Intuition
The function implements ray-casting and geometric distance algorithms. When `measureDist=True`, it returns the signed Euclidean distance $d$ from the point to the nearest polygon edge:
* $d > 0$: inside
* $d = 0$: on edge
* $d < 0$: outside

Setting `measureDist=False` yields qualitative values ($+1, 0, -1$), significantly speeding up computation.

### Key Takeaway
* Use `measureDist=False` for fast binary inclusion checks; use `measureDist=True` to find an object's visual center (maximum inscribed circle).