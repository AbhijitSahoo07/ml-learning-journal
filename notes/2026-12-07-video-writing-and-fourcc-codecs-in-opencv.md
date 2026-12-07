# Video Writing and FourCC Codecs in OpenCV

### Core Concept
Video writing in OpenCV exports processed computer vision frames into playable video files using `cv2.VideoWriter`. FourCC (Four Character Code) defines the specific compression codec that determines the output format, quality, and file size.

### Key Mechanism & Intuition
Initialization requires a filename, a FourCC code, frame rate (FPS), and frame dimensions $(W, H)$. FourCC uses a 4-byte identifier—such as `cv2.VideoWriter_fourcc(*'mp4v')` for MP4 or `*'XVID'` for AVI—to instruct the underlying media framework (e.g., FFmpeg) how to compress sequential pixel arrays.

### Key Takeaway
* Always match the exact frame resolution $(W, H)$ to the writer configuration; mismatched dimensions cause silent write failures resulting in empty video files.