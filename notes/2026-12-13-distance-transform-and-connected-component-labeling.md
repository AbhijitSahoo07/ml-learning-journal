# Distance Transform and Connected Component Labeling

### Core Concept
These are fundamental binary image processing techniques used to extract structural features and isolate distinct objects. They serve as critical preprocessing steps for segmentation, object detection, and tracking in computer vision.

### Key Mechanism & Intuition
**Distance Transform (DT)** calculates the distance from each foreground pixel to the nearest background pixel, commonly using Euclidean metric: $D(p) = \min_{q \in B} ||p - q||_2$, revealing object centroids. **Connected Component Labeling (CCL)** scans binary images using graph traversal (BFS/DFS via 4- or 8-connectivity) to group adjacent foreground pixels into uniquely labeled clusters.

### Key Takeaway
* DT identifies object centers to separate touching boundaries (vital for Watershed segmentation).
* CCL converts raw pixel masks into indexed instances for object counting.