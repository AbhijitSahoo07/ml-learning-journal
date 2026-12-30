# Learning Rate Schedulers: OneCycleLR and Cosine Annealing in YOLO Training

### Core Concept
Learning rate schedulers dynamically adjust step sizes to stabilize gradient descent. In YOLO, they prevent early divergence during complex multi-task loss optimization (bounding boxes, classes, objectness) and ensure convergence to sharp minima.

### Key Mechanism & Intuition
* **Cosine Annealing** decays learning rate following a cosine curve $\eta_t = \eta_{min} + \frac{1}{2}(\eta_{max} - \eta_{min})(1 + \cos(\frac{t}{T}\pi))$, providing a smooth descent without abrupt drops.
* **OneCycleLR** ramps up to a peak before decaying, using momentum inversely to quickly escape suboptimal saddle points and accelerate training.

### Key Takeaway
* Use **OneCycleLR** for fast, "super-convergence" training from scratch.
* Choose **Cosine Annealing** (YOLO default) for fine-tuning to reliably maximize mAP.