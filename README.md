# RealSense Hand Tracking
This is just a project for our Virtual Reality class.
## Requirements
### Python 3.9-3.11
### Pip packages:
- pyrealsense2
- numpy
- opencv-python
- mediapipe version == 0.9.0.1


## Setup

for other pip packages:
```bash
pip install pyrealsense2 opencv-python numpy
```
for mediapipe version == 0.9.0.1:
```bash
pip install mediapipe-0.9.0.1-cp310-cp310-win_amd64.whl
```

## Start

### 1. Calibrate Camera (Not really needed)
```bash
python realsense_calibrate.py
```
- Press `s` to save images (10+ images from different angles)
- Press `q` to finish capture
- Press `c` to set chessboard as coordinate origin

### 2. Run Hand Tracking
```bash
python track_hand_marker.py
```

## Other files
- `realsense_reader.py` - Hand tracking
- `realsense_hand_transform.py` - Coordinate transformation
- `matrix/` - Calibration data
- `capture/` - Saved images