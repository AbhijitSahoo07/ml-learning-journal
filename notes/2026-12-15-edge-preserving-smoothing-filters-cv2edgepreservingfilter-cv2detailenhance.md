# Edge-Preserving Smoothing Filters (cv2.edgePreservingFilter, cv2.detailEnhance)

### Core Concept
Edge-preserving filters smooth an image's flat textures to reduce noise while maintaining sharp, critical object boundaries. Unlike standard blurs, they prevent details from washing out.

### How It Works
These filters evaluate local pixel variance and color gradients using domain transform techniques. Smoothing applies only across pixels with similar values, stopping abruptly at high-gradient edges. `cv2.detailEnhance` amplifies these preserved edges, while `cv2.edgePreservingFilter` flattens homogenous regions.

### Key Takeaway
- Use them for photorealistic noise reduction, digital painting effects, or boosting edge sharpness without generating halo artifacts.