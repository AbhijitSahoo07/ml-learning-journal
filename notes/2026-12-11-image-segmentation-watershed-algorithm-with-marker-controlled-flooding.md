# Image Segmentation: Watershed Algorithm with Marker-Controlled Flooding

### Core Concept
The marker-controlled watershed algorithm is a classic segmentation technique that treats grayscale images as topographic relief to separate touching objects. Markers prevent the severe over-segmentation typical of standard watershed transforms.

### Key Mechanism & Intuition
The image gradient acts as a surface where edges represent high ridges and interiors represent valleys. User-defined or automated "markers" (internal and external) serve as the only sources from which simulated water rises. Water floods upward from these seeds; where distinct basins meet along high-gradient boundaries, watershed barrier lines are built to isolate individual objects.

### Key Takeaway
- **Edge-Independent Separation:** Crucial for splitting touching or overlapping uniform instances (e.g., cell nuclei).
- **Marker Dependency:** Segmentation quality directly depends on accurate marker placement to suppress spurious local minima.