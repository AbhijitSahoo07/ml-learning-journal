# Flood Fill Algorithm (cv2.floodFill) for Region Segmentation

### Core Concept
Flood fill is a seed-based segmentation algorithm that groups connected pixels sharing similar color or intensity into a unified region. Like the "paint bucket" tool, it isolates homogeneous areas from a starting point.

### How It Works
Starting from a designated seed pixel, `cv2.floodFill` inspects neighboring pixels (4- or 8-connectivity). It incorporates and repaints neighbors if their intensity difference falls within defined lower and upper threshold bounds (`loDiff`, `upDiff`).

### Key Takeaway
- Best for segmenting uniform regions, but highly sensitive to seed selection and noise-induced boundary leaks.