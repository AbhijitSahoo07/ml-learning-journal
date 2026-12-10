# Stereo Vision: Stereo Disparity and Block Matching (StereoBM, StereoSGBM)

### Core Concept
Stereo vision mimics human depth perception by comparing two horizontally offset images. **Disparity** is the pixel shift between identical points in both views, inversely proportional to 3D depth.

### How It Works
**StereoBM** computes disparity by sliding a small pixel window along rectified horizontal epipolar lines using sum-of-absolute-differences. **StereoSGBM** improves this by enforcing 1D smoothness constraints across multiple directional paths, penalizing abrupt depth jumps to handle textureless regions better.

### Key Takeaway
- Use StereoBM for real-time speed on low-power devices; use StereoSGBM for higher accuracy and fewer edge artifacts.