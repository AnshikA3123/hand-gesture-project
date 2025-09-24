Overview
This project is an Air Drawing application that allows users to draw in the air using hand gestures captured through a webcam. 
The project leverages OpenCV for real-time video processing and HSV color space to track a colored object (like a finger tip or colored marker) for gesture-based drawing.
It provides an interactive way to draw without touching a physical surface, showcasing computer vision and image processing techniques in action.

Features
Real-time hand gesture tracking using a webcam.
Drawing in the air with a colored pointer.
Color detection using HSV (Hue, Saturation, Value) color space for accurate tracking under varying lighting conditions.
Clear interface for drawing, erasing, and resetting the canvas.
Lightweight and easy-to-run Python application.

Technologies Used
Python 3.x
OpenCV – For video capture and image processing.
NumPy – For efficient numerical operations on arrays.
HSV Color Space – For robust color-based object detection.

How It Works
The application captures video frames from the webcam.
The frames are converted to HSV color space to detect the chosen color of the pointer.
Using contour detection, the application identifies the tip of the pointer.
The detected pointer coordinates are used to draw on a virtual canvas in real time.
Additional gestures or key presses can clear or reset the canvas.
