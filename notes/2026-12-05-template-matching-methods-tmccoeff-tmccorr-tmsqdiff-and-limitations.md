# Template Matching: Methods (TM_CCOEFF, TM_CCORR, TM_SQDIFF) and Limitations

### Core Concept
Template matching is a computer vision technique to find a template's location within a larger image by sliding it across and computing similarity. It enables simple object detection without training a machine learning model.

### Key Mechanism & Intuition
Different metrics quantify the pixel overlap:
- **`TM_SQDIFF`**: Sum of squared differences; best match is the global minimum ($\sum(T - I)^2 \approx 0$).
- **`TM_CCORR`**: Multiplicative correlation; higher values mean higher similarity ($\sum T \cdot I$).
- **`TM_CCOEFF`**: Correlation coefficient; subtracts the mean first, handling brightness offsets robustly.

### Key Takeaway
- Not scale- or rotation-invariant; real-world usage fails under perspective, lighting, or size shifts.
- Use `cv2.matchTemplate()` for rigid icons; use feature descriptors (e.g., SIFT, ORB) for robust matching.