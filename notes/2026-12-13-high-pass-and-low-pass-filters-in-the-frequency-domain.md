# High-Pass and Low-Pass Filters in the Frequency Domain

### Core Concept
Frequency filters modify image data transformed via the Fourier Transform ($2\text{D-DFT}$) to isolate structural patterns. They are essential preprocessing tools in computer vision for noise removal and feature enhancement.

### Key Mechanism & Intuition
An image is transformed into frequency space $F(u,v)$ and multiplied element-wise by a filter mask $H(u,v)$, where $G(u,v) = F(u,v) \cdot H(u,v)$. **Low-Pass Filters (LPF)** attenuate high frequencies ($H(u,v) \to 0$ at large distances from the center), smoothing the image. **High-Pass Filters (HPF)** block low frequencies, highlighting edges and fine details.

### Key Takeaway
* **LPF = Blurring/Denoising:** Retains global shape, discards noise.
* **HPF = Edge Detection:** Discards uniform regions, sharpens structural boundaries.