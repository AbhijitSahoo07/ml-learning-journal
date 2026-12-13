# Color-Based Object Segmentation in HSV Color Space

### Core Concept
HSV segmentation isolates objects by separating chromatic content from illumination. Unlike RGB, it provides robust feature extraction for computer vision tasks under variable lighting conditions.

### Key Mechanism & Intuition
HSV decouples color into **Hue** (dominant wavelength, $0^\circ\text{–}360^\circ$), **Saturation** (color purity), and **Value** (brightness). Segmentation applies a threshold mask $M(x, y)$ such that:
$$M(x,y) = \mathbb{I}(H_{min} \le H \le H_{max} \land S_{min} \le S \le S_{max} \land V_{min} \le V \le V_{max})$$
By filtering primarily on Hue and Saturation, models remain invariant to shadows and brightness shifts.

### Key Takeaway
- **Robustness**: Always prefer HSV over RGB for color-based tracking to avoid illumination sensitivity.
- **Edge Case**: Red wraps around the $0^\circ/360^\circ$ boundary, requiring two distinct Hue range masks combined via a bitwise OR.