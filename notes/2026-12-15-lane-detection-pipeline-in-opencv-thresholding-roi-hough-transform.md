# Lane Detection Pipeline in OpenCV (Thresholding, ROI, Hough Transform)

### Core Concept
The lane detection pipeline is a foundational computer vision workflow that extracts road boundaries from video feeds to enable autonomous navigation. It serves as an interpretable, lightweight alternative or precursor to deep learning models.

### Key Mechanism & Intuition
The pipeline first isolates lane features using color thresholding and Canny edge detection. A polygonal **Region of Interest (ROI)** mask is applied to discard irrelevant visual data (like the sky). Finally, the **Hough Transform** maps spatial edge pixels $(x, y)$ into Hough parameter space using:
$$\rho = x \cos\theta + y \sin\theta$$
Intersections in this accumulator space reveal the dominant linear lane markings.

### Key Takeaway
- Fast and computationally inexpensive, but struggles with curved lanes, shadows, and weather without adaptive thresholding or deep learning hybrids.