# OpenCV Tracking API: KCF, CSRT, and MOSSE Trackers

### Core Concept
OpenCV’s tracking API provides real-time single-object tracking across video frames without running costly deep-learning detectors continuously. It balances inference speed against spatial accuracy using classical computer vision methods.

### Key Mechanism & Intuition
These algorithms model tracking as a correlation problem:
* **MOSSE**: Uses basic correlation filters in the Fourier domain ($\mathcal{F}$) via $\frac{A}{B}$ formulations, prioritizing extreme speed ($>400$ FPS).
* **KCF**: Enhances MOSSE by leveraging kernel methods and circulant matrices to exploit overlapping image patches efficiently.
* **CSRT**: Adds spatial reliability channel masks to handle non-rectangular objects and deformation, maximizing accuracy at lower frame rates.

### Key Takeaway
* Use **CSRT** for high-accuracy tracking through occlusions.
* Use **MOSSE** or **KCF** for resource-constrained, high-speed embedded systems.