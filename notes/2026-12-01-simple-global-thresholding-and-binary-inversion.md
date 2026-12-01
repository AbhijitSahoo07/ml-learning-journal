# Simple Global Thresholding and Binary Inversion

### Core Concept
Simple global thresholding converts a grayscale image into a binary black-and-white image using a single fixed cutoff value. Binary inversion flips this result, turning white pixels black and black pixels white.

### How It Works
Every pixel is compared to a chosen threshold $T$. In standard binary thresholding, pixels $> T$ become $255$ (white) and the rest become $0$ (black); inverted thresholding reverses this condition, assigning $255$ to pixels $\le T$.

### Key Takeaway
- Fast and effective for high-contrast images, but struggles when lighting is uneven across the scene.