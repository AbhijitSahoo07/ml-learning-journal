# YOLOv6 Decoupled Head and Task-Aligned Assigner (TAL)

### Core Concept
YOLOv6 separates classification and localization into independent branches using a **Decoupled Head**, while **Task-Aligned Assigner (TAL)** dynamically assigns labels by jointly evaluating both tasks.

### How It Works
The decoupled head processes features through separate convolutional layers to prevent task conflict. TAL then scores anchor quality using the metric $t = s^\alpha \times IoU^\beta$, dynamically selecting anchors that excel at both classification confidence ($s$) and bounding box accuracy ($IoU$).

### Key Takeaway
- Decoupling removes task competition, while TAL ensures predictions have high class confidence and precise spatial alignment simultaneously.