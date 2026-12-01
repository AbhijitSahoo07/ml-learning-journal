# Adaptive Thresholding: Mean and Gaussian Adaptive Methods

### Core Concept
Adaptive thresholding segments images by calculating dynamic thresholds for different regions instead of using a single global value. It effectively binarizes images with non-uniform lighting and shadows.

### How It Works
The algorithm slides a local window across pixels to compute each threshold $T$. The **Mean** method averages neighboring pixel intensities, while the **Gaussian** method uses a distance-weighted sum where closer pixels influence the threshold more heavily. Both subtract a constant $C$ to fine-tune sensitivity.

### Key Takeaway
- Use Gaussian thresholding for natural gradients and noise; use Mean for uniform, high-contrast text.