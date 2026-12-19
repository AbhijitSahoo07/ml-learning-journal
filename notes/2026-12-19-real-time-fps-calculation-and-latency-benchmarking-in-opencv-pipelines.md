# Real-time FPS Calculation and Latency Benchmarking in OpenCV Pipelines

### Core Concept
Real-time FPS and latency benchmarking measures the throughput and end-to-end processing delay of computer vision pipelines. It ensures deployed machine learning models meet strict real-world inference and operational timing constraints.

### Key Mechanism & Intuition
Benchmark latency by timestamping frames with `cv2.getTickCount()` or monotonic timers before capture and after post-processing. Calculate instantaneous FPS as $\text{FPS} = \frac{1}{\Delta t_{\text{total}}}$ where $\Delta t_{\text{total}} = t_{\text{end}} - t_{\text{start}}$, or use exponential moving averages ($\text{EMA}_t = \alpha \cdot \text{FPS}_{\text{curr}} + (1 - \alpha) \cdot \text{EMA}_{t-1}$) to smooth noisy frame fluctuations.

### Key Takeaway
* Never benchmark model inference alone; capture, preprocessing, and display I/O often dominate actual pipeline latency.