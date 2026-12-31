# Object Keypoint Similarity (OKS) Metric in YOLO Pose Estimation

### Core Concept
Object Keypoint Similarity (OKS) is the standard evaluation metric for pose estimation, serving as the keypoint equivalent to bounding-box IoU. It measures the spatial agreement between predicted keypoints and ground-truth coordinates.

### Key Mechanism & Intuition
OKS calculates normalized distance using:  
$OKS = \frac{\sum_i \exp(-d_i^2 / (2 s^2 \sigma_i^2)) \delta(v_i > 0)}{\sum_i \delta(v_i > 0)}$  
Here, $d_i$ is Euclidean distance, $s$ is object scale (area), and $\sigma_i$ is a per-keypoint constant accounting for anatomical labeling variance (e.g., hips have higher tolerance than eyes). It outputs a score from 0 to 1.

### Key Takeaway
* **Scale-invariant**: Dynamically adjusts tolerances based on subject size and joint difficulty.
* **COCO Benchmark**: Thresholding OKS (e.g., $AP_{50}$, $AP_{75}$) determines precision in YOLO pose models.