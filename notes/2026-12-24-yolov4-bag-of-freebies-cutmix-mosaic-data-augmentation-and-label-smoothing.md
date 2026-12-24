# YOLOv4 Bag of Freebies: CutMix, Mosaic Data Augmentation, and Label Smoothing

### Core Concept
The "Bag of Freebies" refers to training-only techniques that significantly improve model accuracy without increasing inference time. CutMix, Mosaic, and Label Smoothing act as regularizers to boost generalization.

### How It Works
Mosaic blends four training images into one, enhancing context diversity, while CutMix patches one image into another with proportional label mixing. Label Smoothing softens rigid one-hot targets (e.g., changing 1 to 0.9), preventing overconfident predictions.

### Key Takeaway
- Get free accuracy boosts and reduced overfitting at zero computational cost during deployment.