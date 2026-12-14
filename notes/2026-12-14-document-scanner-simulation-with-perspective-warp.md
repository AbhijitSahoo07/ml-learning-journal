# Document Scanner Simulation with Perspective Warp

### Core Concept
Document scanner simulation rectifies tilted or skewed photos of documents into flat, top-down views. It is a critical preprocessing and data-augmentation step for optical character recognition (OCR) and layout analysis models.

### Key Mechanism & Intuition
The process detects a document's four corners and maps them to a rectangular output using a $3 \times 3$ homography matrix $H$. Calculated via the Direct Linear Transformation (DLT) on the four point correspondences, the projectivity $x' \sim Hx$ transforms arbitrary quadrilateral coordinates into an orthogonal plane, effectively removing 3D tilt.

### Key Takeaway
* **Real-world edge:** Essential for OCR pipelines to eliminate distortion and dramatically reduce character-recognition error rates.