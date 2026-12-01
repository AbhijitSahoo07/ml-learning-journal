# Otsu's Binarization for Automatic Threshold Computation

### Core Concept
Otsu’s binarization is an unsupervised, parameter-free algorithm that automatically calculates the optimal global threshold to convert a grayscale image into a binary image. It is a fundamental preprocessing step in computer vision for image segmentation and feature extraction.

### Key Mechanism & Intuition
The algorithm iterates through all possible pixel intensity thresholds, treating the histogram as a bimodal distribution (foreground and background). It selects the threshold $t^*$ that maximizes between-class variance $\sigma_B^2(t)$ (or equivalently minimizes within-class variance $\sigma_W^2(t)$):
$$\sigma_B^2(t) = \omega_0(t)\omega_1(t)[\mu_0(t) - \mu_1(t)]^2$$

### Key Takeaway
* Best for images with clear, bimodal histograms; it fails under heavy noise or non-uniform lighting.