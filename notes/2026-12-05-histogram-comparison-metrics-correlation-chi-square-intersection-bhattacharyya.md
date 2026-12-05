# Histogram Comparison Metrics (Correlation, Chi-Square, Intersection, Bhattacharyya)

### Core Concept
Histogram comparison metrics quantify the similarity between two discrete probability distributions. They are vital in computer vision and classification tasks for matching color, texture, and feature representations.

### Key Mechanism & Intuition
Each metric computes similarity differently across bins $i$:
* **Correlation:** Pearson's coefficient; measures linear tracking ($1.0$ is perfect match).
* **Chi-Square ($\chi^2$):** $\sum \frac{(H_1(i)-H_2(i))^2}{H_1(i)+H_2(i)}$; assesses goodness-of-fit ($0$ is exact match).
* **Intersection:** $\sum \min(H_1(i), H_2(i))$; calculates overlapping distribution area.
* **Bhattacharyya:** Measures distribution overlap via $D_B = \sqrt{1 - \sum \sqrt{H_1(i) H_2(i)}}$; robust to variations.

### Key Takeaway
* Use **Intersection** for speed, and **Bhattacharyya** when comparing normalized distributions with varying sample sizes.