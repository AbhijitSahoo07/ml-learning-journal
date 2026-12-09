# Object Tracking: Meanshift Algorithm in OpenCV

### Core Concept
Meanshift tracking in OpenCV is a non-parametric clustering algorithm that tracks objects across video frames by finding the mode of a feature distribution. It provides real-time, lightweight tracking without requiring heavy deep-learning inference.

### Key Mechanism & Intuition
The target is represented by a color histogram (typically HSV), converted to a probability distribution via histogram backprojection. Meanshift places a search window over this map and iteratively shifts its center to the weighted mean of the pixels using the gradient ascent:
$$m(x) = \frac{\sum x_i K(x_i - x)}{\sum K(x_i - x)}$$
The window converges where target density is highest.

### Key Takeaway
* **Limitation:** Fails during scale changes (use CamShift instead) or rapid, abrupt object motion.