# Image Pyramids Blending and Laplacian Blending

### Core Concept
Laplacian pyramid blending is a multiresolution technique that seamlessly merges two images without visible seams or ghosting artifacts. It matters in computer vision for image stitching, data augmentation, and compositing.

### Key Mechanism & Intuition
Images are decomposed into Gaussian pyramids (low frequencies) and Laplacian pyramids (bandpass details), where $L_i = G_i - \text{expand}(G_{i+1})$. Each level is linearly blended using a Gaussian-blurred mask pyramid: $L_{blend}^i = M_i \cdot L_A^i + (1 - M_i) \cdot L_B^i$. Reconstructing from the collapsed levels blends fine details over a narrow transition and smooth structures broadly.

### Key Takeaway
- Frequency-separated blending prevents both sharp edge cuts and blurry overlap transitions.