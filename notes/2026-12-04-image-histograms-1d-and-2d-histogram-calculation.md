# Image Histograms: 1D and 2D Histogram Calculation

### Core Concept
An image histogram visualizes pixel intensity distributions by counting frequency across defined bins. While a 1D histogram analyzes a single channel (like grayscale), a 2D histogram measures the joint distribution of two channels (such as Hue and Saturation).

### How It Works
Pixels are mapped to bins based on intensity values; for 1D, bin counts increment per pixel: $H(i) = \sum \mathbb{I}(I(x,y) = i)$. For 2D, counts increment at coordinate pairs: $H(i, j) = \sum \mathbb{I}(I_1(x,y)=i \land I_2(x,y)=j)$.

### Key Takeaway
- 1D histograms optimize contrast adjustments; 2D histograms enable color-based object tracking and segmentation.