# Triangle Thresholding Method in OpenCV

### Core Concept
The Triangle algorithm is an automatic, shape-based thresholding method designed for unimodal image histograms. It is implemented in OpenCV by combining `cv2.THRESH_BINARY` with the `cv2.THRESH_TRIANGLE` flag.

### How It Works
A line is drawn from the histogram's primary peak to the furthest non-zero intensity value. The algorithm then calculates perpendicular distances from this line to all histogram points in between, setting the threshold at the point of maximum distance.

### Key Takeaway
- Best for images with skewed, single-peak histograms where Otsu's bimodal assumption fails.