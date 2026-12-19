# Image Quality Metrics: PSNR (Peak Signal-to-Noise Ratio) and SSIM in OpenCV

### Core Concept
PSNR and SSIM evaluate image reconstruction quality in vision tasks like super-resolution and denoising. They quantify how closely an output matches the ground truth.

### Key Mechanism & Intuition
PSNR measures absolute pixel-level error via Mean Squared Error (MSE): $\text{PSNR} = 10 \cdot \log_{10}(\frac{MAX_I^2}{\text{MSE}})$, calculated using `cv2.PSNR()`. Higher dB indicates lower noise. In contrast, SSIM (Structural Similarity Index) mimics human visual perception by comparing luminance, contrast, and structure over local windows, producing values from -1 to 1 (implemented via Gaussian blurring).

### Key Takeaway
- **PSNR:** Fast and pixel-exact, but ignores human visual perception.
- **SSIM:** Perceptually accurate; preferred for human-centric image generation.