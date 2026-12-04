# Autonomous Delivery Robot

A low-cost, camera-driven delivery rover built as our final-year B.Sc. thesis at the
Department of Computer Science and Engineering, **Brac University** (Spring 2023).
The rover runs on a Raspberry Pi. It follows the road with a lane-detection pipeline
and a behavioural-cloning CNN, stops for obstacles using SSD MobileNet V3 object
detection and sonar, and navigates to a destination with GPS.

📄 **Published thesis:** [*Autonomous Delivery Robot*, Brac University Institutional Repository](http://hdl.handle.net/10361/21308)
(a local copy is in [`docs/Autonomous_Delivery_Robot.pdf`](docs/Autonomous_Delivery_Robot.pdf))

**Authors:** Sarin Rahman Zavin, **Kazi Habibur Rahaman**, Safat Ahmed Nayeem,
SK Rubayet Bin Mujahid, Swapnil Sarkar
**Supervisor:** Dr. Md. Khalilur Rahman

---

## My contribution: Kazi Habibur Rahaman

My main responsibility was the **lane detection** system (Chapter 8 of the thesis,
code in [`lane_detection/`](lane_detection)). I also helped with the project as a
whole: integration and testing on the rover, data collection, and writing the thesis.

### Lane detection pipeline

The module takes a camera frame and returns a **normalised curve value in [-1, 1]**.
A negative value means the road bends left and a positive value means it bends right.
The rover turns this value into steering. All of it is built with OpenCV and NumPy
and runs in real time on the Raspberry Pi at 480×240.

| Step | What it does | Where |
|---|---|---|
| **1. Thresholding** | Converts the frame to HSV and keeps only road-coloured pixels to get a binary lane mask. The HSV bounds are tuned with an interactive trackbar tool. | `utlis.thresholding`, `ColorPickerScript.py` |
| **2. Warping** | Applies a perspective transform to get a *bird's-eye view* of the road ahead, so a straight road becomes a rectangle and curves are easy to measure. The four source points can be adjusted live with trackbars. | `utlis.warpImg`, `utlis.initializeTrackbars`, `utlis.valTrackbars` |
| **3. Histogram** | Sums the binary pixels in each column. Columns below a noise threshold (a percentage of the maximum) are discarded, and the remaining indices are averaged to get the lane's base point. The **bottom ¼** of the image gives the lane centre, so a fixed centre line can't cause false curves. The whole image gives the curve's average point. The curve is the difference between the two. | `utlis.getHistogram` |
| **4. Averaging** | Smooths the curve over a sliding window of the last 10 frames to reduce jitter. | `LaneDetectionModule.getLaneCurve` |
| **5. Displaying** | Inverse-warps the lane, overlays it in green on the original frame, draws the curve indicator, and stacks every stage into one debug window. | `getLaneCurve`, `utlis.stackImages` |

**Run it** (plays the sample road video `1.mp4` in a loop):

```bash
cd lane_detection
python LaneDetectionModule.py
```

Use the *Trackbars* window to adjust the warp points. To pick new HSV thresholds
for a different road surface, run `python ColorPickerScript.py`.

### Overall project work

Besides lane detection, I worked with the team on the rest of the system:

<!-- TODO(Habib): replace these with the specific parts you worked on -->
- integrating lane detection with the rest of the rover's software
- testing the complete system
- writing the thesis

---

## Repository layout

```
.
├── lane_detection/        # Lane detection (my main contribution)
│   ├── LaneDetectionModule.py   # getLaneCurve(): full 5-step pipeline + demo
│   ├── utlis.py                 # thresholding, warping, histogram, image stacking
│   ├── ColorPickerScript.py     # HSV range picker for tuning thresholds
│   └── 1.mp4                    # sample road video used by both scripts
├── robot/                 # Code that runs on the Raspberry Pi
│   ├── main.py                  # main loop: joystick driving + data recording
│   ├── motor.py                 # BTS7960 dual motor driver control (PWM)
│   ├── joystick.py              # DualShock 4 input via pygame
│   ├── webcam.py                # camera capture
│   ├── data.py                  # saves frames + steering log for training
│   ├── gps.py                   # reads GNSS fix (AT+CGNSINF over serial)
│   ├── gps_controller.py        # checks arrival at a target coordinate
│   ├── startup_countdown.py     # small startup-delay helper
│   └── collected_data/log_6.csv # steering log of a recorded driving session
├── behavioral_cloning/    # Steering CNN (NVIDIA-style), trained on simulator & real data
│   ├── TrainingSimulation.py    # balance → augment → train → model.h5
│   ├── TestSimulation.py        # drives the Udacity simulator via socket.io
│   ├── RunMain.py               # runs the model on frames from testroad.mp4
│   ├── Utilis.py                # data loading, augmentation, preprocessing, model
│   ├── base_code/, altered code/  # earlier/alternate versions of the scripts
│   ├── model.h5, models/        # trained models (latest, 1st track, 2nd track)
│   ├── testroad.mp4             # sample road video for RunMain.py
│   └── myData/driving_log.csv   # steering log of the training data
├── object_detection/      # SSD MobileNet V3 (COCO) obstacle detection
│   ├── main.py                  # detection with non-max suppression
│   ├── detect_simple.py         # simpler version without NMS
│   └── frozen_inference_graph.pb, *.pbtxt, coco.names  # pre-trained model + labels
└── docs/
    └── Autonomous_Delivery_Robot.pdf   # the thesis
```

### Not included in this repository

To keep the repository small, these large files are not published. They are
listed in `.gitignore`, so they can stay in a local copy of the project.

| File(s) | Size | What it is |
|---|---|---|
| `simulator/` | ~330 MB | [Udacity self-driving car simulator](https://github.com/udacity/self-driving-car-sim) (Windows build) and ~6,000 frames recorded in it. Download the simulator from Udacity to run `TestSimulation.py`. |
| `lane_detection/2.mp4`, `lane_detection/vid.mp4` | 238 MB, 4 MB | Extra road videos used while developing lane detection. `1.mp4` is enough to run the demo. |
| `behavioral_cloning/2.mp4` | 4.5 MB | Extra road video. |
| `behavioral_cloning/myData/IMG/`, `robot/collected_data/dataset/`, `Data.rar` | ~30 MB | Raw camera frames collected on the rover for training. Only the steering logs (`.csv`) are kept. New data can be recorded with `robot/main.py` and `robot/data.py`. |

The thesis PDF includes figures of the training data, lane detection stages and test runs.

## System overview

- **Hardware:** a steel and aluminium tracked chassis with two 24 V geared DC motors
  (BTS7960 drivers), a Raspberry Pi as the main computer, USB camera, HC-SR04 sonar and a
  GPS module on an Arduino (serial link to the Pi), and a DualShock 4 for manual driving.
- **Data collection:** the rover is driven manually with the controller while
  `robot/data.py` saves each camera frame together with its steering value.
- **Steering model:** the data is balanced, augmented (pan, zoom, brightness, flip),
  cropped, converted to YUV, blurred and resized to 200×66, then used to train an
  NVIDIA-style CNN that predicts the steering angle.
- **Perception:** lane detection gives the road curvature, and SSD MobileNet V3 and the sonar
  detect obstacles such as people so the rover can stop.
- **Navigation:** GPS coordinates are compared against waypoints planned with GraphHopper.

## Requirements

Python 3.7, OpenCV, NumPy, pandas, TensorFlow/Keras, scikit-learn, imgaug, matplotlib,
pygame, pyserial, and RPi.GPIO (on the Pi). The simulator scripts also need
python-socketio, eventlet, Flask and Pillow.
