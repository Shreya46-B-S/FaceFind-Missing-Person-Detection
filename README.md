# FaceFind – Missing Person Detection System

## Project Overview
FaceFind is a web-based missing person detection system developed using Python and Flask. It uses facial recognition techniques to identify registered individuals from uploaded images, videos, and a live camera feed.

The system uses MTCNN for face detection and alignment and FaceNet for generating facial embeddings and matching faces against the available dataset.

## Key Features
- User registration and login.
- Upload missing person details and photographs.
- Face detection and recognition from images.
- Face recognition from video files.
- Live camera-based face recognition.
- Search for registered records by name.
- SQLite database integration.

## Technologies Used
- Python
- Flask
- OpenCV
- MTCNN
- FaceNet
- TensorFlow
- NumPy
- SQLite
- HTML and CSS

## Project Structure
- `app.py` – Flask application and routing.
- `recognition.py` – Face recognition functionality.
- `recognition_image.py` – Image-based recognition.
- `recognition_video.py` – Video and live-camera recognition.
- `image_dataset.py` – Dataset creation and face embedding generation.
- `detect_and_align.py` – Face detection and alignment using MTCNN.
- `templates/` – HTML templates.
- `static/` – Static website resources.
- `20170512-110547/ids/` – Identity dataset directory.

## Model Files
The FaceNet model and TensorFlow checkpoint files are not included in this public repository because of their size. The MTCNN weight files are required for face detection.

Place the required model files in the expected directory before running the application.

## Database
The application uses SQLite to store user and missing-person records. The database is created by the application when it is run.

## Academic Project
FaceFind was developed as an academic project to explore facial recognition, computer vision, and web application development.