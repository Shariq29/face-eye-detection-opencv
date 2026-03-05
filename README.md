# Face and Eye Detection using OpenCV

This project demonstrates **real-time face and eye detection using Python and OpenCV**.
It uses **Haar Cascade classifiers** to detect human faces and eyes from a webcam feed.

## Features

* Real-time webcam face detection
* Eye detection inside detected faces
* Uses pre-trained Haar Cascade models
* Simple and lightweight implementation

## Technologies Used

* Python
* OpenCV
* Haar Cascade Classifier
* Computer Vision

## How It Works

1. The webcam captures frames continuously.
2. Each frame is converted to **grayscale** for faster processing.
3. The **Haar Cascade face classifier** detects faces.
4. Within each detected face region, the **eye classifier** detects eyes.
5. Rectangles are drawn around detected faces and eyes.

## Installation

Clone the repository:

git clone https://github.com/yourusername/face-eye-detection-opencv.git

Install dependencies:

pip install -r requirements.txt

## Run the Project

python face_eye_detection.py

Press **Q** to exit the webcam window.

## Project Structure

face-eye-detection-opencv/
│
├── face_eye_detection.py
├── requirements.txt
└── README.md

## Output

The program opens the webcam and detects:

* Faces (blue rectangle)
* Eyes (green rectangle)

## Future Improvements

* Use deep learning models for better accuracy
* Face recognition support
* Mask detection
* Emotion detection

## Author

Shariq
