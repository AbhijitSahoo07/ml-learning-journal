# Fast Explicit Diffusion and Anisotropic Diffusion Filtering

### Core Concept
Anisotropic diffusion removes image noise while preserving critical edges by adapting smoothing locally. Fast Explicit Diffusion (FED) accelerates this process, enabling ultra-fast, edge-aware image preprocessing in computer vision pipelines.

### Key Mechanism & Intuition
Standard anisotropic diffusion (Perona-Malik) uses a PDE $\partial_t I = \text{div}(g(\|\nabla I\|) \nabla I)$, reducing conductivity $g$ across high gradients (edges). FED solves the PDE using explicit Euler steps with varying, cycle-based step sizes $\tau_i$, breaking the standard stability limit $\tau \leq 1/4$ and achieving orders-of-magnitude speedups over implicit solvers.

### Key Takeaway
* FED provides edge-preserving feature enhancement at a fraction of standard PDE computational costs, ideal for real-time vision tasks.