# Hand Gesture Recognition (C++)

Real-time webcam hand gesture recognition using the
[MediaPipe Tasks](https://ai.google.dev/edge/mediapipe/solutions/vision/gesture_recognizer)
`GestureRecognizer` C++ API and OpenCV.

## Features

- Detects up to 2 hands simultaneously
- 21 landmarks per hand, drawn with per-finger colours
- Recognizes 7 built-in gestures + `None`:
  `Closed_Fist`, `Open_Palm`, `Pointing_Up`, `Thumb_Up`, `Thumb_Down`,
  `Victory`, `ILoveYou`
- Live FPS counter, handedness label (Left/Right), confidence overlay
- Keyboard controls: `Q`/`ESC` to quit, `SPACE` to pause

## Files

| File | Purpose |
|------|---------|
| `hand_gesture_recognition.cpp` | Main program |
| `BUILD` | Bazel build (recommended on Linux/macOS) |
| `CMakeLists.txt` | CMake build (Windows / IDE friendly) |
| `SETUP.md` | Step-by-step build & run guide |

## Quick start

See [`SETUP.md`](SETUP.md). Short version:

```bash
# 1. Get the model
# Pre-bundled at: C:\Users\media\mediapipe_python\mediapipe-env\Include\gesture_recognizer.task
# Or download from:
# https://storage.googleapis.com/mediapipe-models/gesture_recognizer/gesture_recognizer/float16/latest/gesture_recognizer.task

# 2. Build (Bazel, after dropping into the MediaPipe tree)
bazel build -c opt //mediapipe/examples/desktop/hand_gesture:hand_gesture_recognition

# 3. Run
./hand_gesture_recognition /path/to/gesture_recognizer.task 0
```

## License

MIT (or whichever you prefer — adjust before publishing).
