# Road Lane Detection with OpenCV

## Objective
This project implements a classical computer vision pipeline to identify and delineate road lane boundaries from forward-facing vehicle camera imagery. By combining spatial thresholding, region masking, and edge feature extraction with the Probabilistic Hough Transform, the workflow isolates lane markers from surrounding asphalt and background scenery, producing continuous left and right lane approximations suitable for basic autonomous driving and driver assistance applications.

## Algorithm / Approach
The lane detection pipeline processes road images through the following sequential stages:

1. **Grayscale Conversion and Thresholding**: The input image (960x540 resolution) is converted from BGR to grayscale. A global binary intensity threshold is applied to emphasize high-reflectance lane markers against darker road surfaces.
2. **Region of Interest (ROI) Masking**: A polygonal mask is constructed to focus exclusively on the driving corridor ahead (trapezoid covering vertices `(100, 540)`, `(900, 540)`, `(515, 320)`, and `(450, 320)`). A bitwise AND operation eliminates peripheral scenery, sky, and adjacent lane distractions.
3. **Edge Detection and Filtering**: Canny edge detection (thresholds 50 and 150) isolates strong spatial gradients within the ROI, followed by a 5x5 Gaussian blur to suppress noise.
4. **Hough Line Transform**: The Probabilistic Hough Line Transform (`cv2.HoughLinesP`) extracts discrete coordinate segments representing potential lane lines.
5. **Slope Partitioning and Extrapolation**:
   - Segments are partitioned into left and right candidates based on their slope in image coordinates (negative slope indicates the left lane boundary, positive slope indicates the right).
   - Average slope and intercept values are calculated for each candidate partition.
   - The averaged line equations are extrapolated between the upper ROI horizon boundary ($y = 340$) and the lower frame boundary ($y = 540$), rendering two unified lane overlays.

## Results
The implementation in `Lane-Detection.ipynb` evaluates `Lane-Image.jpg` and produces visual outputs at each processing phase:
- **Intermediate Diagnostics**: Figures display grayscale conversion, binary intensity thresholding, polygonal ROI masking, Canny edge detection, and Gaussian smoothing.
- **Line Extraction**: The Hough transform isolates 55 raw line segments capturing segments of both lane boundaries.
- **Extrapolated Output**: The comparative before-and-after visualization demonstrates the transformation from fragmented multi-segment detections into two continuous, solid lane boundary lines spanning the driving corridor. All result figures are preserved within the notebook outputs.

## References
- OpenCV Library Documentation: [OpenCV Image Processing Tutorials](https://docs.opencv.org/)
- Canny, J., "A Computational Approach to Edge Detection," IEEE Transactions on Pattern Analysis and Machine Intelligence, Vol. PAMI-8, No. 6, pp. 679-698, 1986.
- Duda, R. O. and Hart, P. E., "Use of the Hough Transformation to Detect Lines and Curves in Pictures," Communications of the ACM, Vol. 15, No. 1, pp. 11-15, 1972.
