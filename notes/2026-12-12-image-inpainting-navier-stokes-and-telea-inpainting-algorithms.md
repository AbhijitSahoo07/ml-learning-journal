# Image Inpainting: Navier-Stokes and Telea Inpainting Algorithms

### Core Concept
Classical inpainting reconstructs missing or damaged image regions using surrounding pixel information. **Navier-Stokes** and **Telea** algorithms are foundational non-deep learning methods for removing scratches, text, or small objects.

### Key Mechanism & Intuition
* **Navier-Stokes**: Treats pixel intensities as a fluid stream, propagating isophotes (edges of constant brightness) into the target region while conserving vorticity: $\nabla \cdot (\nabla^\perp I \cdot \nabla \Delta I) = 0$.
* **Telea**: Uses the Fast Marching Method (FMM) to traverse the boundary inward, filling target pixels with a normalized, weighted average of known neighbors.

### Key Takeaway
* Fast, parameter-light baselines ideal for thin artifacts and textureless gaps; deep learning (e.g., GANs, diffusion) is preferred for large-scale semantic synthesis.