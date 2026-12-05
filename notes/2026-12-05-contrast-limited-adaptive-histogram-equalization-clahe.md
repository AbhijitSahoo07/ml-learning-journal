# Contrast Limited Adaptive Histogram Equalization (CLAHE)

### Core Concept
CLAHE is an advanced computer vision preprocessing technique that enhances local image contrast while preventing noise over-amplification. It is critical for improving feature visibility in medical imaging and low-light object detection datasets.

### Key Mechanism & Intuition
CLAHE divides an image into small, contextual grid tiles (e.g., $8 \times 8$). It computes a histogram for each tile and clips frequencies exceeding a predefined clip limit, redistributing excess pixels uniformly before applying histogram equalization. Finally, it uses bilinear interpolation across tile boundaries to eliminate artificial block borders.

### Key Takeaway
* **Rule of Thumb:** Use CLAHE instead of standard histogram equalization (AHE) to boost feature detection without amplifying background noise.