# YOLO Dataset Formats: TXT Annotations, Class IDs, and Directory Hierarchies

### Core Concept
The YOLO format organizes object detection data using normalized text annotations paired directly with images in a standardized folder structure. It optimizes speed and simplicity by avoiding heavy metadata files like JSON or XML.

### How It Works
Each image has a matching `.txt` file containing rows formatted as `<class-id> <x_center> <y_center> <width> <height>`, normalized from 0 to 1. Directories are strictly split into parallel `images/` and `labels/` folders, each divided into `train`, `val`, and `test` subsets.

### Key Takeaway
- Class IDs are zero-indexed (`0` to `N-1`), and coordinates must always be relative to total image dimensions.