# BGR-to-CIE Luv Webcam Stream

A Python script using **OpenCV** that captures real-time video from a webcam or video file, converts each BGR frame into **CIE Luv** color space (`cv2.COLOR_BGR2Luv`), and displays the result in a window until exited.

## Features
- **CIE Luv Conversion:** Converts incoming BGR frames into CIE L\*u\*v\* color space using `cv2.cvtColor(..., cv2.COLOR_BGR2Luv)`.
- **Configurable Video Source:** Supports a camera index (`0` by default) or a video file path via `VIDEO_SOURCE`.
- **Safe Cleanup:** Checks stream readiness and frame reads, and releases the camera and OpenCV windows when pressing `e` or reaching the end of a file.

## Result

<div align="center">
<img src="Result/input.jpg" width="150">
<img src="Result/input_l.png" width="150">
<img src="Result/input_luv.png" width="150">
<img src="Result/input_u.png" width="150">
<img src="Result/input_v.png" width="150">
</div>

## Prerequisites
- **Python 3.8+**
- **OpenCV (`opencv-python`)**:
  ```bash
  pip install opencv-python
