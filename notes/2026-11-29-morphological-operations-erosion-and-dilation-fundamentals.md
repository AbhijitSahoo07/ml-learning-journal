# Morphological Operations: Erosion and Dilation Fundamentals

### Core Concept
Morphological operations are non-linear, shape-based image processing techniques that process binary or grayscale images using a small kernel called a *structuring element*. They are vital in computer vision preprocessing to eliminate noise, separate objects, and accentuate features.

### Key Mechanism & Intuition
Both operations slide a structuring element $B$ over image $A$:
- **Erosion ($A \ominus B$):** A pixel is kept only if the kernel completely fits inside the foreground ($1$). It strips away boundary pixels, shrinking objects and removing small noise.
- **Dilation ($A \oplus B$):** A pixel is turned on if at least one kernel pixel overlaps the foreground. It expands boundaries, filling small holes and connecting disjoint regions.

### Key Takeaway
- **Erosion shrinks** to remove noise; **dilation expands** to close gaps.
- Combining them yields **Opening** (erosion then dilation, removes noise) and **Closing** (dilation then erosion, closes holes).