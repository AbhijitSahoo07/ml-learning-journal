# Object Tracking: Camshift (Continuously Adaptive Mean Shift) Algorithm

### Core Concept
CAMShift is an efficient visual tracking algorithm that enhances standard Mean Shift by dynamically adjusting the search window's size and orientation. It is vital for real-time tracking of non-rigid objects, like faces, undergoing scale and rotation changes.

### Key Mechanism & Intuition
It operates on a color probability distribution (back-projection map). After Mean Shift converges to the distribution's mode, CAMShift calculates the zeroth and second-order image moments:
$$M_{00} = \sum_x \sum_y I(x,y)$$
The zeroth moment $M_{00}$ dynamically rescales the window size, while second moments determine object orientation.

### Key Takeaway
- **Pros/Cons:** Extremely fast and handles scaling, but easily fails during sudden occlusions or background color clutter.