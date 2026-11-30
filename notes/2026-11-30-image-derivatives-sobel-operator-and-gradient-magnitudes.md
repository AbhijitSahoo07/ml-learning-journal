# Image Derivatives: Sobel Operator and Gradient Magnitudes

### Core Concept
Image derivatives measure pixel intensity changes to detect edges. The Sobel operator approximates these derivatives by computing directional gradients along the horizontal ($G_x$) and vertical ($G_y$) axes.

### How It Works
It convolves an image with two separate $3 \times 3$ kernels, smoothing the image while calculating differences. The total edge strength, or gradient magnitude, is computed using the Euclidean norm: $G = \sqrt{G_x^2 + G_y^2}$.

### Key Takeaway
- Combines Gaussian smoothing with differentiation to detect clear object boundaries while suppressing high-frequency noise.