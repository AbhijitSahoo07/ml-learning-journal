# Morphological Gradient, Top Hat, and Black Hat Transforms

### Core Concept
These advanced morphological operations isolate edges, details, and contrast variations in images. They reveal subtle features that simple thresholding misses by combining standard dilation and erosion.

### How It Works
- **Morphological Gradient:** Subtracts the eroded image from the dilated image to extract object boundaries.
- **Top Hat:** Subtracts the opened image from the original, highlighting elements brighter than their surroundings.
- **Black Hat:** Subtracts the original image from the closed image, revealing elements darker than their background.

### Key Takeaway
- Use Gradient for edge detection; use Top Hat and Black Hat for non-uniform illumination correction.