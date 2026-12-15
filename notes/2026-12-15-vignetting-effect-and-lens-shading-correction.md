# Vignetting Effect and Lens Shading Correction

### Core Concept
Vignetting is the unintended radial darkening toward an image's periphery caused by lens geometry and sensor physics. Lens Shading Correction (LSC) removes this artifact during ISP preprocessing to ensure uniform brightness, preventing computer vision models from learning spatially biased features.

### Key Mechanism & Intuition
Natural vignetting roughly follows the $\cos^4(\theta)$ law, attenuating intensity as the incident angle $\theta$ increases. LSC compensates by applying an inverse, spatially varying 2D gain map $G(x, y)$ such that the corrected pixel is:
$$I_{\text{corrected}}(x, y) = I(x, y) \cdot G(x, y)$$

### Key Takeaway
* Failing to correct vignetting introduces location-dependent photometric drift, degrading object detection and segmentation at image margins.