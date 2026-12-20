# Fast NMS and Matrix NMS for Real-Time Inference

### Core Concept
Standard Non-Maximum Suppression (NMS) is an inherently sequential post-processing bottleneck in object detection. **Fast NMS** and **Matrix NMS** parallelize duplicate suppression directly on GPUs, enabling true end-to-end real-time inference.

### Key Mechanism & Intuition
Instead of iteratively suppressing boxes, **Fast NMS** computes an IoU matrix $X$ across top candidates concurrently, zeroing out boxes with lower scores via matrix operations (though with minor recall drop). **Matrix NMS** eliminates thresholding penalties by computing a continuous decay factor based on IoU overlap:
$decay = f(\text{IoU}_{i,j})$.
It applies this mask in a single matrix operation, preserving accuracy while matching parallel speeds.

### Key Takeaway
* Eliminates the sequential GPU-to-CPU synchronization bottleneck.
* Critical for real-time one-stage detectors (e.g., SOLOV2, YOLACT) needing 30+ FPS.