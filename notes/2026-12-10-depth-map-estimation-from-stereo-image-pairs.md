# Depth Map Estimation from Stereo Image Pairs

### Core Concept
Depth map estimation predicts 3D distance from two synchronized 2D cameras mimicking human binocular vision. It calculates pixel displacement between images to reconstruct spatial geometry.

### How It Works
Images are rectified to align horizontally, and matching pixels are identified along scanlines to find **disparity** ($d$). Depth ($Z$) is computed via triangulation using focal length ($f$) and baseline distance ($B$): 

$$Z = \frac{f \cdot B}{d}$$

### Key Takeaway
- Depth is inversely proportional to disparity: closer objects shift significantly, while distant objects barely move.