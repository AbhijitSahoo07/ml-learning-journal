# OpenCV DNN Module: Blob From Image Preprocessing and Normalization

### Core Concept
`cv2.dnn.blobFromImage` transforms standard image data into an NCHW (batch, channel, height, width) tensor ("blob") required for deep neural networks. It automates essential preprocessing steps in a single optimized C++ call.

### Key Mechanism & Intuition
The function resizes spatial dimensions, swaps color channels (BGR to RGB), and applies affine normalization per pixel $x$: 
$$\text{Output} = (x - \text{mean}) \times \text{scalefactor}$$
Subtracting the dataset mean centers the input around zero, while the scaling factor handles range conversion (e.g., $1/255$ for $[0, 1]$ mapping), stabilizing network gradients.

### Key Takeaway
* Always match the target model’s original preprocessing params (e.g., exact mean tuples and scaling).
* Produces ready-to-infer 4D tensors for `.setInput()`.