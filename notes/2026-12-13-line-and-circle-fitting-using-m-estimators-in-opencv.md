# Line and Circle Fitting using M-Estimators in OpenCV

### Core Concept
M-estimators provide robust line and circle fitting by minimizing a loss function less sensitive to outliers than standard least squares. They enable reliable geometric shape detection in noisy computer vision and machine learning pipelines.

### Key Mechanism & Intuition
Standard least squares squares residuals ($r_i^2$), allowing outliers to disproportionately skew the fit. M-estimators replace this with a robust objective $\sum \rho(r_i)$, where $\rho$ downweights large errors. OpenCV's `fitLine()` implements this via Iteratively Reweighted Least Squares (IRLS), supporting robust kernels like Huber or Cauchy to dynamically penalize distant points.

### Key Takeaway
- **Robustness**: M-estimators offer a deterministic, computationally lighter alternative to RANSAC for low-to-moderate outlier ratios.