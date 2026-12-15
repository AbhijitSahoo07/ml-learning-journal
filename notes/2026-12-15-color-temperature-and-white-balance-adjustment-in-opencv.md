# Color Temperature and White Balance Adjustment in OpenCV

### Core Concept
Color temperature defines an image's warm (yellow) or cool (blue) tint based on the Kelvin scale. White balance neutralizes these ambient lighting color casts, ensuring neutral objects appear truly white in OpenCV.

### How It Works
OpenCV manipulates color balance by adjusting individual BGR channel gains. The classic Gray World algorithm assumes the average scene color is neutral gray and scales the blue and red channels relative to green:

$$I_{balanced} = I \times \left(\frac{\mu_{gray}}{\mu_{channel}}\right)$$

### Key Takeaway
- Balance images in OpenCV by scaling B and R channel intensities, or use `cv2.xphoto.createSimpleWB()` for automatic correction.