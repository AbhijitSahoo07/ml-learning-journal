# Image Smoothing: Median Blurring for Salt-and-Pepper Noise

### Core Concept
Median blurring is a non-linear filtering technique used to denoise images corrupted by salt-and-pepper noise (sparse extreme black and white pixels). It preserves sharp edges better than linear filters, which is crucial for computer vision preprocessing.

### Key Mechanism & Intuition
A sliding kernel of size $k \times k$ covers a neighborhood of pixels. Instead of averaging, it sorts all neighborhood pixel values and replaces the target center pixel with the median: $I_{\text{new}}(x, y) = \text{median}(\{I(x+i, y+j)\})$. Extreme outlier noise values fall at the sorted list's ends, effectively eliminating them.

### Key Takeaway
* Use median filtering over Gaussian blur when dealing with impulse noise to avoid blurring structural edges.