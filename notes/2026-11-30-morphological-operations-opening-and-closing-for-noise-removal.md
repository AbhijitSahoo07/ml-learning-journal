# Morphological Operations: Opening and Closing for Noise Removal

### Core Concept
Morphological opening and closing are non-linear, shape-based image processing techniques used to eliminate noise and clean binary or grayscale masks for computer vision pipelines. 

### Key Mechanism & Intuition
Both operations apply a predefined kernel called a structuring element ($B$) via erosion ($\ominus$) and dilation ($\oplus$). 
- **Opening** ($A \circ B = (A \ominus B) \oplus B$) erodes first to eliminate small foreground noise (bright specks), then dilates to restore original object sizes.
- **Closing** ($A \bullet B = (A \oplus B) \ominus B$) dilates first to bridge small holes and gaps, then erodes to preserve scale.

### Key Takeaway
- Remember: **Opening removes exterior specks**; **Closing fills interior holes**. Use them to preprocess segmentation masks.