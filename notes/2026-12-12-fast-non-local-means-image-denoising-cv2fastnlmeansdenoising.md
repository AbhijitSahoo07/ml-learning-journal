# Fast Non-Local Means Image Denoising (cv2.fastNlMeansDenoising)

### Core Concept
`cv2.fastNlMeansDenoising` is an advanced computer vision algorithm that removes image noise by exploiting self-similarity across an entire image rather than just local neighborhoods. It serves as a vital preprocessing step to boost downstream ML feature extraction.

### Key Mechanism & Intuition
Instead of averaging neighboring pixels, it computes a target pixel's value as a weighted average of similar patches across a search window. The weight $w(p, q) \propto \exp\left(-\frac{\|B(p) - B(q)\|^2}{h^2}\right)$ depends on the Euclidean distance between patches $B$, scaled by filtering parameter $h$. 

### Key Takeaway
* Superior edge preservation compared to Gaussian or median filters.
* Parameter $h$ directly controls denoising strength—higher values smooth noise aggressively but risk blurring fine details.