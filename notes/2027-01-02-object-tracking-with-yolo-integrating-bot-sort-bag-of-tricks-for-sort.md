# Object Tracking with YOLO: Integrating BoT-SORT (Bag of Tricks for SORT)

### Core Concept
BoT-SORT combines YOLO's real-time object detection with an enhanced tracking-by-detection framework to maintain accurate object identities across video frames. It addresses common tracking failures like occlusions, camera motion, and ID switches.

### Key Mechanism & Intuition
YOLO extracts bounding boxes and visual embeddings, which BoT-SORT associates via a fused cost matrix: $C = \alpha C_{IoU} + (1-\alpha) C_{ReID}$. It uses Camera Motion Compensation (GMC) to correct for moving viewpoints and modifies the Kalman Filter state to directly model bounding box width and height $[x, y, w, h]$ rather than aspect ratios.

### Key Takeaway
* BoT-SORT is state-of-the-art for dynamic cameras, trading negligible latency for vastly reduced ID switches.