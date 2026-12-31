# Overfitting Detection and Regularization in YOLO Training

### Core Concept
Overfitting occurs when a YOLO model memorizes training images instead of generalizing object features, harming real-world detection accuracy. It is detected when training loss drops while validation loss climbs, or validation mAP plateaus and degrades.

### How It Works
YOLO combats this using aggressive data augmentations like Mosaic and MixUp to expose the network to diverse, synthetic scenes. It also applies weight decay ($L_2$ regularization) to penalize oversized weights and uses early stopping to halt training at peak validation mAP.

### Key Takeaway
- Track validation loss and mAP together; use Mosaic augmentation and weight decay to enforce generalization.