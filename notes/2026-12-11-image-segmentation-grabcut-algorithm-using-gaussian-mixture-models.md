# Image Segmentation: GrabCut Algorithm using Gaussian Mixture Models

### Core Concept
GrabCut is an interactive image segmentation algorithm that extracts foreground objects from backgrounds with minimal user input. It improves traditional Graph Cuts by modeling complex color distributions using Gaussian Mixture Models (GMMs).

### Key Mechanism & Intuition
The user defines a bounding box around the foreground. GrabCut fits two full-covariance GMMs (foreground and background) over RGB pixel values. It creates a graph where edge weights reflect color likelihoods from the GMMs (t-links) and spatial pixel contrast (n-links), then iteratively applies **min-cut/max-flow** to optimize segmentation labels until energy converges.

### Key Takeaway
- Combines probabilistic color modeling (GMMs) with spatial regularization (graph cuts) to handle soft transitions.
- High-yield interview point: GMM parameters and pixel labels are updated iteratively in an EM-like fashion.