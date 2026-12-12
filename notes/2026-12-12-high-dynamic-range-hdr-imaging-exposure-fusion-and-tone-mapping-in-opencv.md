# High Dynamic Range (HDR) Imaging: Exposure Fusion and Tone Mapping in OpenCV

### Core Concept
HDR imaging merges multiple bracketed exposures to capture both extreme shadows and highlights. It is crucial in computer vision to prevent feature loss from under- or over-exposure before feeding images into machine learning models.

### Key Mechanism & Intuition
* **HDR & Tone Mapping:** OpenCV's `createCalibrateDebevec` estimates the camera response function to generate a 32-bit radiance map, which tone mappers (e.g., `createTonemapDurand`) compress back to 8-bit displays.
* **Exposure Fusion:** Mertens' approach (`createMergeMertens`) bypasses the 32-bit radiance map entirely, blending images directly using quality weights $W = C \times E \times S$ (contrast, exposure, saturation) via multi-scale Laplacian pyramids.

### Key Takeaway
* Use **Mertens Exposure Fusion** when camera exposure times are unknown; it's computationally faster and avoids tone-mapping artifacts.