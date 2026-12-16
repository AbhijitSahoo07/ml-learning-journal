# Polar Coordinate Transformations (cv2.linearPolar, cv2.logPolar)

### Core Concept
Polar transformations remap Cartesian coordinates $(x, y)$ into magnitude-angle space $(r, \theta)$. In computer vision, they convert rotational and scaling variations into simple linear shifts, simplifying invariant pattern recognition.

### Key Mechanism & Intuition
* `cv2.linearPolar` maps radius linearly: $r = \sqrt{(x-x_c)^2 + (y-y_c)^2}$ and $\theta = \arctan2(y-y_c, x-x_c)$. Rotations around the center $(x_c, y_c)$ become vertical translations.
* `cv2.logPolar` maps the logarithm of the radius: $\rho = \ln(r)$. This mimics human foveal vision, where scaling transforms into horizontal shifts, enabling rotation- and scale-invariant template matching.

### Key Takeaway
* Crucial for Fourier-Mellin transforms and circular object analysis (e.g., iris recognition), turning complex 2D geometric changes into basic 1D shifts.