# SN.AI.l educational robot

**Matthew Sakhno · Robotics engineering internship · ISIR, Sorbonne Université · 2025**

SN.AI.l gives students a physical robot they can drive, observe, and program through a browser. On the ISIR team, I built the browser interface, integrated navigation and vision on the Jetson, and designed the control board that moves the robot.

![SN.AI.l on the lab workbench with its blue shell and forward-facing depth camera](https://matthewsakhno.com/wp-content/uploads/2021/06/snail-doc-image-1.webp)

## What students can do

Students drive the robot, record sensor inputs, and test a change to the robot’s behavior. I built a Blockly editor so beginners could assemble programs visually, plus a Python editor for students ready to write code. An exercise can use camera detections and estimated distance to decide when the robot should stop.

## How I connected the system

| Layer | Contribution |
|---|---|
| Browser | Live camera and controls, 3D point-cloud viewer, Blockly and Python editors |
| Jetson Orin Nano | FastAPI, ROS 2 navigation, Dockerized RTAB-Map, and object recognition |
| Motion controller | Custom ESP32 board that drives the wheels and returns encoder data |

<img src="docs/diagrams/snail-control-and-feedback.png" width="492" alt="Browser controls and depth and lidar sensors connect to the Jetson. The Jetson exchanges motion commands and odometry with the ESP32, which drives the stepper channels and reads encoder feedback.">

[Editable diagram source](docs/diagrams/snail-control-and-feedback.mmd)

I deployed RTAB-Map on the Jetson and displayed its point cloud with three.js. The mapper uses wheel odometry alongside LiDAR scans to estimate motion. During the object recognition demo, estimating distance from pixels inside the detection box let a program act on what it saw. That estimate can also pick up background pixels, which gives students a concrete limitation to explore.

## In the demos

- [Object recognition](https://www.youtube.com/watch?v=cZcFlaRdrOE) shows detections in the browser.
- [Visual programming](https://www.youtube.com/watch?v=qjsBGq3vpX0) shows the student-facing editor.
- [Motion-control PCB](snail-motion-control.md) covers the four-layer board, power sequencing, and hardware bring-up.

[Full SN.AI.l case study](https://matthewsakhno.com/sn-ai-l-building-an-ai-robot-at-isir/)
