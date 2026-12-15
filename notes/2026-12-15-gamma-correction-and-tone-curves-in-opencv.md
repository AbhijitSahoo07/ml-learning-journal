# Gamma Correction and Tone Curves in OpenCV

### Core Concept
Gamma correction and tone curves are non-linear operations that adjust an image's luminance and contrast to mimic human perception. In computer vision, they serve as crucial preprocessing and data augmentation techniques to normalize lighting variations across training datasets.

### Key Mechanism & Intuition
The transformation scales pixel values to $[0, 1]$ and applies the power-law function $V_{out} = V_{in}^\gamma$. When $\gamma < 1$, shadows brighten without clipping highlights; when $\gamma > 1$, the image darkens. In OpenCV, applying this pixel-by-pixel is slow, so it is efficiently implemented using `cv2.LUT()` (Look-Up Table).

### Key Takeaway
* Use `cv2.LUT()` with precomputed 256-element arrays for real-time inference and data augmentation.
* $\gamma < 1$ enhances underexposed images; $\gamma > 1$ compresses bright, overexposed scenes.