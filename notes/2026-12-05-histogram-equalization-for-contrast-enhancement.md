# Histogram Equalization for Contrast Enhancement

### Core Concept
Histogram Equalization (HE) is an image processing technique that enhances visual contrast by flattening an image's pixel intensity distribution. In machine learning, it serves as a vital preprocessing step to normalize lighting variations across computer vision datasets.

### Key Mechanism & Intuition
HE spreads out the most frequent intensity values using the image's Cumulative Distribution Function ($CDF$). It maps an input intensity $v$ to a new level using $T(v) = \text{round}\left(\frac{CDF(v) - CDF_{min}}{(M \times N) - CDF_{min}} \times (L - 1)\right)$, where $M \times N$ is the total pixel count and $L$ is the number of gray levels.

### Key Takeaway
- Stretches dynamic range globally, but can amplify background noise.
- Use **CLAHE** (Contrast Limited Adaptive HE) for local, artifact-free contrast adjustment.