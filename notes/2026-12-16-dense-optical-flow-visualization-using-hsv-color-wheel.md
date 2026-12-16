# Dense Optical Flow Visualization using HSV Color Wheel

### Core Concept
Dense optical flow estimates pixel-level motion across video frames, yielding a 2D velocity vector $(u, v)$ per pixel. The HSV color wheel visualizes this motion as an intuitive, human-interpretable RGB image.

### Key Mechanism & Intuition
The displacement vector is converted to polar coordinates:
- **Hue ($H$)** encodes motion direction: $\theta = \operatorname{atan2}(v, u)$, mapped to the color circle ($[0, 360^\circ]$).
- **Saturation ($S$)** is typically fixed to maximum ($255$) for vividness.
- **Value ($V$)** represents motion magnitude (speed): $r = \sqrt{u^2 + v^2}$, normalized to brightness.

### Key Takeaway
* Direction determines color, while speed dictates brightness—enabling instant qualitative debugging of motion segmentation models.