# Minimum Enclosing Circle and Fitted Ellipses for Contours

### Core Concept
These geometric primitives approximate object boundaries extracted from computer vision contours. They simplify complex shapes into compact, rotation-invariant descriptors for classification, tracking, and feature engineering.

### Key Mechanism & Intuition
* **Minimum Enclosing Circle:** Computes the smallest circle $(x-x_c)^2 + (y-y_c)^2 \le r^2$ completely bounding the contour, typically via Welzl’s linear-time algorithm.
* **Fitted Ellipse:** Uses algebraic distance minimization (e.g., Fitzgibbon’s direct least-squares) to fit an ellipse to contour points. It provides critical orientation ($\theta$) and aspect ratio ($a/b$) based on second-order central image moments.

### Key Takeaway
* Circles deliver fast, rotation-invariant scale metrics; ellipses capture object eccentricity and directional orientation.