# Transfer Learning and Fine-Tuning Strategies on Custom YOLO Datasets

### Core Concept
Transfer learning adapts a YOLO model pre-trained on massive datasets (like COCO) to detect new, domain-specific objects. Instead of training from scratch, it leverages existing low-level feature detectors like edges and textures.

### How It Works
First, freeze the backbone layers to retain general visual representations while training only the detection head on custom classes. Next, unfreeze the upper backbone layers and fine-tune end-to-end with a lower learning rate ($lr \approx 10^{-4}$) to prevent catastrophic forgetting.

### Key Takeaway
- Freezing the backbone stabilizes training on small datasets; fine-tuning higher layers maximizes final bounding-box accuracy.