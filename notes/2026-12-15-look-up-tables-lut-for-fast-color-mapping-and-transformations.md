# Look-Up Tables (LUT) for Fast Color Mapping and Transformations

### Core Concept
A Look-Up Table (LUT) is a precomputed array that maps input pixel values directly to output colors. It bypasses expensive, complex mathematical transformations during real-time image processing.

### How It Works
Instead of calculating nonlinear functions per pixel, the system uses the pixel’s RGB values as array indices to retrieve transformed colors. 3D LUTs sample a color cube and use trilinear interpolation to approximate values between discrete grid points.

### Key Takeaway
- LUTs provide $O(1)$ constant-time performance, making them the industry standard for real-time video grading, tone mapping, and mobile neural inference.