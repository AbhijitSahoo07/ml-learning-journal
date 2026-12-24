# YOLOv7 Trainable Bag-of-Freebies and Coarse-to-Fine Lead Guided Head

### Core Concept
YOLOv7 introduces trainable "Bag-of-Freebies" (BoF)—optimization methods that boost inference accuracy without raising inference latency. Its coarse-to-fine lead guided head uses the final "lead" prediction layer to supervise auxiliary layers, accelerating training convergence and boosting precision.

### Key Mechanism & Intuition
The lead head holds higher representational capacity, generating soft label distributions ($y_{soft}$) rather than fixed ground truth. In coarse-to-fine assignment, the lead head receives strict, high-confidence "fine" targets, while the auxiliary head gets relaxed "coarse" targets to boost recall. During inference, auxiliary heads are stripped away via re-parameterization, ensuring zero extra compute.

### Key Takeaway
- **Free Accuracy:** Delivers state-of-the-art detection precision with zero runtime speed penalty via structural re-parameterization.
- **Hierarchical Supervision:** The lead head acts as a teacher, guiding auxiliary layers with dynamic label assignment.