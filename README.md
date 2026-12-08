<div align="center">
  <h1>AirCanvas</h1>
  <p>A desktop whiteboard that uses a webcam to turn hand gestures into brush strokes, shapes, and erasing.</p>
  <p>
    <a href="https://github.com/BlxrryFxce17/AirCanvas/releases/latest"><img src="https://img.shields.io/badge/Windows_Download-000000?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Windows Download" /></a>
    <a href="https://akash-portfolio-psi-five.vercel.app/projects/aircanvas/preview.mp4"><img src="https://img.shields.io/badge/Watch_Demo-6944CE?style=for-the-badge" alt="Watch Demo" /></a>
    <a href="#getting-started"><img src="https://img.shields.io/badge/Getting_Started-1D4ED8?style=for-the-badge" alt="Getting Started" /></a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/OpenCV-565BC7?style=for-the-badge&amp;logo=opencv&amp;logoColor=white" alt="OpenCV" />
    <img src="https://img.shields.io/badge/MediaPipe-1D4ED8?style=for-the-badge&amp;logo=mediapipe&amp;logoColor=white" alt="MediaPipe" />
    <img src="https://img.shields.io/badge/NumPy-245D8A?style=for-the-badge&amp;logo=numpy&amp;logoColor=white" alt="NumPy" />
  </p>
</div>

---

## Features

- Draw freehand with your index finger; the landmark depth adjusts brush thickness.
- Pinch and drag to preview and place circles, rectangles, triangles, or lines.
- Choose colors and brush settings from on-screen controls; use gestures or keyboard shortcuts to undo, clear, and save.
- MediaPipe estimates hand landmarks on the video frames. OpenCV renders the controls and composites a NumPy canvas over the webcam image. Interpolation reduces visible jitter.

## Getting Started

On Windows, the [latest release](https://github.com/BlxrryFxce17/AirCanvas/releases/latest) offers an executable. To run from source, use Python 3.12, a desktop GUI, and a working webcam:

```bash
git clone https://github.com/BlxrryFxce17/AirCanvas.git
cd AirCanvas
python -m pip install -r requirements.txt
python main.py
```

Run from the repository root so [`handTracker.py`](handTracker.py) can find the bundled `hand_landmarker.task` model. If tracking is inconsistent, use even lighting, keep your hand in the frame, and check that another app is not using the camera.

## Gesture guide

| Gesture | Action |
| --- | --- |
| Index finger up | Draw freehand on the board |
| Index and middle fingers up | Hover; erase inside the enabled whiteboard |
| Pinky only | Undo the last saved canvas state |
| Index and pinky up | Cycle circle, rectangle, triangle, and line |
| Index and thumb pinch | Set a starting point, drag to preview, and release to commit |
| Four fingers up | Clear the canvas |

The toolbar also supports mouse selection. With the OpenCV window focused, press `1`–`4` to select shapes, `u` to undo, `c` to clear, `s` to save a timestamped PNG in the current folder, or `Esc` to exit.

Tracking depends on the camera, lighting, and hand angle. The [recorded preview](https://akash-portfolio-psi-five.vercel.app/projects/aircanvas/preview.mp4) demonstrates the app with scripted inputs; it is not a hosted drawing surface.
