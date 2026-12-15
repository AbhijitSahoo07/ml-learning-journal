# Image Sharpening using Unsharp Masking in OpenCV

### Core Concept
Unsharp masking is a linear filtering technique used to enhance high-frequency edge details, counteracting blurriness before feeding images into computer vision models.

### Key Mechanism & Intuition
The algorithm subtracts a smoothed version of an image from the original to isolate edges (the "mask"), then scales and adds them back. Using Gaussian blur, the sharpened image is computed as:
$I_{\text{sharp}} = I + \alpha \cdot (I - I_{\text{blurred}})$
In OpenCV, this is implemented efficiently via `cv2.addWeighted()` to blend the original and blurred matrices.

### Key Takeaway
* Increases edge contrast without altering overall illumination, boosting feature extraction performance.
* **Caution:** Over-amplifying $\alpha$ amplifies sensor noise.