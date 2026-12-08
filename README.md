# Face Recognition (webcam)

Recognizes known faces in a live webcam feed. Each detected face gets a box and a
name label: **green** if it matches a known person, **red** ("Unknown") if not.

Built with [face_recognition](https://github.com/ageitgey/face_recognition) (dlib)
and OpenCV.

## How it works

1. Loads the reference photos (`obama.jpg`, `rafdy.jpg`, `basuki.jpg`) and computes a
   face encoding for each.
2. Reads frames from the default webcam, shrinks them to 1/4 size for speed, and runs
   detection on every other frame.
3. Compares each face found against the known encodings. The closest match wins if
   it is within the library's default tolerance (0.6); otherwise the face is "Unknown".
4. Draws the boxes and labels. Recognized names are also printed to the terminal.

## Requirements

- Python 3
- A webcam
- [CMake](https://cmake.org/), needed to build `dlib`

## Setup

```bash
brew install cmake          # macOS; on Linux use your package manager
python3 -m venv .venv
source .venv/bin/activate
pip install face_recognition opencv-python numpy
```

The `venv/` folder in this repo is out of date (Python 3.7, none of the dependencies
installed), so create a fresh environment as shown above.

## Usage

Run it from the repo folder, because the photo paths are relative:

```bash
python testing.py
```

On macOS, allow camera access for your terminal app in
**System Settings → Privacy & Security → Camera**.

Press **q** in the video window to quit.

## Adding a person

The known faces are currently hard-coded in `testing.py`.

1. Add a clear, front-facing photo with one face in it, e.g. `alice.jpg`.
2. Load it and add the encoding and name to the two lists, in the same position:

```python
alice_image = face_recognition.load_image_file("alice.jpg")
alice_face_encoding = face_recognition.face_encodings(alice_image)[0]

known_face_encodings = [obama_face_encoding, rafdy_face_encoding, basuki_face_encoding, alice_face_encoding]
known_face_names = ["Barack Obama", "rafdy", "basuki", "Alice"]
```

## Files

| File | Purpose |
|---|---|
| `testing.py` | The webcam recognition script |
| `obama.jpg`, `rafdy.jpg`, `basuki.jpg` | Reference photos of the known faces |
| `test.jpg` | Sample image (not used by the script) |

## Known issues

- With recent versions of `dlib`/`face_recognition`, the color conversion
  `small_frame[:, :, ::-1]` can fail with
  `TypeError: compute_face_descriptor(): incompatible function arguments`.
  Replace it with `cv2.cvtColor(small_frame, cv2.COLOR_BGR2RGB)`.
- If a reference photo has no detectable face, the script stops at startup with an
  `IndexError`.
- If the webcam can't be opened, the script crashes on the first frame.
