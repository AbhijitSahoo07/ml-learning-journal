# Non-Maximum Suppression (NMS): Greedy Algorithm and Suppression Thresholds

### Core Concept
Non-Maximum Suppression (NMS) is a post-processing algorithm in object detection that eliminates redundant, overlapping bounding boxes, ensuring each physical object is detected only once.

### Key Mechanism & Intuition
NMS iteratively sorts remaining boxes by confidence score, greedily selects the highest-scoring box, and discards all other boxes whose Intersection over Union ($\text{IoU} = \frac{\text{Area of Overlap}}{\text{Area of Union}}$) with it exceeds a suppression threshold $\tau$. The process repeats until no boxes remain.

### Key Takeaway
- High $\tau$ causes false positives (duplicate detections); low $\tau$ causes false negatives (misses occluded objects).
- Standard NMS fails in dense crowds, motivating alternatives like Soft-NMS.