# Angle Representation and Probabilistic IoU for Oriented Object Detection

### Core Concept
Oriented object detection uses rotated bounding boxes to tightly bound tilted objects, avoiding background noise common in aerial or text imagery. Modeling rotation via standard angle regressions often causes boundary discontinuity issues, motivating probabilistic metrics.

### Key Mechanism & Intuition
Instead of directly predicting periodic angles $\theta$ that suffer from boundary jumps (e.g., $-\pi/2$ vs. $\pi/2$), Probabilistic IoU converts rotated bounding boxes into 2D Gaussian distributions $\mathcal{N}(\mu, \Sigma)$. It computes distance metrics like the Wasserstein distance or Bhattacharyya coefficient:
$$d^2(\mathcal{N}_1, \mathcal{N}_2) = \|\mu_1 - \mu_2\|^2 + \text{Tr}(\Sigma_1 + \Sigma_2 - 2(\Sigma_1^{1/2}\Sigma_2\Sigma_1^{1/2})^{1/2})$$
This bypasses periodic angle representation and provides smooth, differentiable gradients.

### Key Takeaway
* Gaussian modeling makes loss functions continuous and differentiable, effectively eliminating boundary ambiguity.
* Probabilistic IoU natively aligns bounding-box optimization with rotational geometry for stable detector training.