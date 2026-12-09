# Epipolar Geometry and the Essential Matrix

### Core Concept
Epipolar geometry describes the geometric relationship between two stereo camera views observing the same 3D scene. The Essential Matrix ($E$) algebraically captures this relative pose, reducing 2D-to-2D stereo correspondence searches from a full image to a 1D line.

### Key Mechanism & Intuition
For a point observed at normalized coordinates $x$ and $x'$, the epipolar constraint is $x'^T E x = 0$. Here, $E = [t]_\times R$, combining the relative rotation $R$ and translation $t$ (as a skew-symmetric matrix). Geometrically, $Ex$ defines the **epipolar line** in the second image where the matching point must lie.

### Key Takeaway
* **Search Reduction:** Transforms exhaustive 2D matching into efficient 1D line searches.
* **Essential vs. Fundamental:** $E$ operates on calibrated (normalized) coordinates; the Fundamental Matrix ($F = K'^{-T}EK^{-1}$) operates on raw pixel coordinates.