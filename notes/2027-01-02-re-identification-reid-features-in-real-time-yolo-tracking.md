# Re-Identification (ReID) Features in Real-Time YOLO Tracking

### Core Concept
Re-Identification (ReID) extracts distinct visual embeddings for detected objects to maintain consistent tracking identities across frames. It prevents identity switches during occlusions or camera cross-overs where spatial tracking fails.

### Key Mechanism & Intuition
A lightweight CNN or joint detection-embedding head outputs an appearance vector $f \in \mathbb{R}^d$ for each YOLO bounding box. Algorithms like DeepSORT compute the cosine distance between the current detection and a gallery of past tracks:

$$D_{\cos}(u, v) = 1 - \frac{u \cdot v}{\|u\|_2 \|v\|_2}$$

This metric is fused with Kalman filter spatial costs to solve global data association.

### Key Takeaway
- Decouples visual appearance from motion, solving long-term occlusions.
- Joint-detection-and-embedding (JDE) architectures are essential to avoid latency bottlenecks in real-time pipelines.