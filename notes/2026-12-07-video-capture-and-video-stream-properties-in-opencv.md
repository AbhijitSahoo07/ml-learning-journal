# Video Capture and Video Stream Properties in OpenCV

### Core Concept
OpenCV's `cv2.VideoCapture` decodes frame sequences from video files or cameras into NumPy arrays, serving as the primary ingestion pipeline for real-time computer vision models. Reading and setting stream properties ensures consistent input dimensions and inference throughput.

### Key Mechanism & Intuition
Streams are read iteratively via `cap.read()`, returning a status flag and a BGR tensor. Camera dynamics are configured using `cap.get(propId)` and `cap.set(propId, value)`. Managing properties like frame width (`CAP_PROP_FRAME_WIDTH`), height, and frame rate ($FPS = \frac{\text{Frames}}{\Delta t}$) guarantees standard tensor shapes for neural network inputs.

### Key Takeaway
* Video is just stacked image arrays; always check `cap.isOpened()` and release memory via `cap.release()` to avoid resource leakage.