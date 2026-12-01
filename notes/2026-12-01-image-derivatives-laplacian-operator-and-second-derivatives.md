# Image Derivatives: Laplacian Operator and Second Derivatives

### Core Concept
The Laplacian is a second-order derivative operator used in computer vision to detect rapid intensity changes, like edges and blobs. Unlike first derivatives that highlight edge slope, second derivatives identify exact edge boundaries via zero-crossings.

### Key Mechanism & Intuition
It computes the divergence of the image gradient, defined as $\nabla^2 f = \frac{\partial^2 f}{\partial x^2} + \frac{\partial^2 f}{\partial y^2}$. Being isotropic (rotation-invariant), it captures edges in all directions simultaneously. Because second derivatives fiercely amplify noise, it is almost exclusively paired with Gaussian smoothing as the **Laplacian of Gaussian (LoG)** filter.

### Key Takeaway
* Detects edges where the second derivative crosses zero (inflection points).
* Highly sensitive to noise; always smooth images before application.