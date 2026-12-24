# YOLOv4 Bag of Specials: Mish Activation, SPP, and SAM

### Core Concept
The "Bag of Specials" comprises plug-and-play post-processing and architecture modules that significantly boost object detection accuracy with only a marginal increase in inference cost. 

### How It Works
**Mish** ($x \cdot \tanh(\ln(1 + e^x))$) replaces ReLU with a smooth, non-monotonic curve that prevents gradient saturation. **SPP** uses max-pooling across diverse kernel sizes (e.g., $1\times1$, $5\times5$, $13\times13$) to widen the receptive field, while **SAM** (Spatial Attention Module) uses pointwise convolutions and sigmoid gates to focus on salient feature areas.

### Key Takeaway
- They maximize feature expressiveness and contextual awareness without heavy computational overhead.