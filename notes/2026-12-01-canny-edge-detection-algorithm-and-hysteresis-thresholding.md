# Canny Edge Detection Algorithm and Hysteresis Thresholding

### Core Concept
Canny Edge Detection is a multi-stage computer vision algorithm designed to isolate sharp intensity changes while suppressing noise. It identifies robust, single-pixel-wide object boundaries.

### How It Works
The pipeline blurs the image, calculates gradient magnitudes/directions, and applies non-maximum suppression to thin edges. Finally, **hysteresis thresholding** uses dual thresholds: pixels above the high threshold are confirmed edges, while those between the low and high thresholds are retained only if connected to strong edges.

### Key Takeaway
- Hysteresis eliminates spurious noise while preserving continuous, weak edge segments that belong to real contours.