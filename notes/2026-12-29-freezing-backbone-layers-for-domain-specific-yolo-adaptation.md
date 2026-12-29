# Freezing Backbone Layers for Domain-Specific YOLO Adaptation

### Core Concept
Freezing a YOLO backbone preserves pre-trained, general feature extractors (edges, textures) while only training the detection head on domain-specific data. This accelerates training and prevents catastrophic forgetting when adapting to specialized targets.

### Key Mechanism & Intuition
During backpropagation, backbone weights are locked by setting their gradients to zero ($\nabla_{\theta_{\text{backbone}}} \mathcal{L} = 0$). Only the neck and head parameters update: $\theta_{\text{head}} \leftarrow \theta_{\text{head}} - \eta \nabla_{\theta_{\text{head}}} \mathcal{L}$. This drastic parameter reduction acts as strong regularization, avoiding overfitting on small, niche datasets.

### Key Takeaway
- **Rule of thumb:** Freeze the backbone for small datasets; unfreeze lower layers later for fine-grained fine-tuning.