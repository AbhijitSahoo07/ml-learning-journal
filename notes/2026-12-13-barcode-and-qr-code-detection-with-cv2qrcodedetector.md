# Barcode and QR Code Detection with cv2.QRCodeDetector

### Core Concept
`cv2.QRCodeDetector` is OpenCV’s built-in tool for locating and decoding QR codes in images. It bypasses heavy deep learning models, enabling lightweight, real-time edge processing for inventory, authentication, and robotics.

### Key Mechanism & Intuition
The detector first binarizes the image using adaptive thresholding, then searches for the standard $1:1:3:1:1$ finder patterns defining the three locator corners. Using these quad coordinates, it applies a perspective transform matrix $H$ via $x' \sim Hx$ to rectify orientation, sample the grid, and extract data via Reed-Solomon error correction.

### Key Takeaway
* `detectAndDecode()` handles localization and parsing simultaneously.
* Works exclusively for 2D QR codes; use `cv2.barcode.BarcodeDetector` or `pyzbar` for 1D barcodes.