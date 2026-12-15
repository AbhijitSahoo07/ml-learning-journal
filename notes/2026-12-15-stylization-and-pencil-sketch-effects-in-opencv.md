# Stylization and Pencil Sketch Effects in OpenCV

### Core Concept
OpenCV’s stylization and pencil sketch filters are non-photorealistic rendering (NPR) algorithms that transform standard photos into digital art. They matter in computer vision for lightweight image abstraction, artistic data augmentation, and privacy-preserving visual masking.

### Key Mechanism & Intuition
Implemented via `cv2.pencilSketch()` and `cv2.stylize()`, these methods utilize edge-preserving filters based on normalized domain transforms. The algorithm suppresses low-contrast gradients while preserving sharp, high-contrast boundaries using recursive filtering, operating via gradient computation $\nabla I$ to isolate structural outlines from smoothed textures.

### Key Takeaway
- Domain-transform filtering yields real-time, compute-efficient artistic transformations without training complex neural style transfer models.