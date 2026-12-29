# Air drawing

Draw in the air with your finger and watch the strokes appear on screen, tracked from a webcam in real time.

Built with MediaPipe Hand Landmarker and OpenCV. Neon strokes, gesture controls, and a sound triggered by each stroke.

## Running it

    pip install mediapipe opencv-python numpy
    python air_draw.py

Put hand_landmarker.task (MediaPipe's hand landmark model) next to the script.

## Tech

Python, OpenCV, MediaPipe Tasks API. Frame-by-frame hand landmark tracking with smoothing so strokes stay steady.
