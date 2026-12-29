# Mosaic Augmentation: Multi-Image Composition and Context Enrichment

### Core Concept
Mosaic augmentation is a data enhancement technique that stitches four training images into a single mosaic, popularized by YOLOv4. It enriches contextual diversity and exposes object detectors to varied scales and complex backgrounds simultaneously.

### Key Mechanism & Intuition
Four images are randomly resized and cropped, then arranged in a $2 \times 2$ grid around a randomly selected center intersection point $(x_c, y_c)$. Bounding boxes are clipped to the new frame. This effectively quadruples the batch context, allowing the model to learn small objects and varied perspectives without increasing the physical batch size.

### Key Takeaway
* **Batch Efficiency:** Reduces reliance on large mini-batch sizes for robust Batch Normalization.
* **Small Object Boost:** Drastically improves small object detection by naturally downscaling targets.