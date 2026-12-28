<img src="assets/header.svg" width="100%" alt="Piyush Mishra, robotics engineer. One metal bird in three stages: copper with gears, green glowing code, then flying with a green glow. Born in Mechanics. Trained by Code. Becoming Autonomous.">

# Hi, I'm Piyush

**I build robots that learn, and the physics that keeps them in line.**

A learned model is good at proposing an action, but it can't always tell when it's wrong. So my robots carry tripwires: rules built from physics that can limit an action, refuse it or stop the arm.

I trained as a mechanical engineer, moved into computer vision, then took an MSc in Robotics at the University of Bristol as a Think Big Scholar.

**Building robots? [Message me on LinkedIn](https://www.linkedin.com/in/pkm29).** I'm based in India and available immediately.

## Two robots at work

| Gemini plans, physics approves, the arm packs | A VLA model sorts blocks by feel |
|---|---|
| [<img src="assets/packing.gif" width="100%" alt="A robot arm places toilet paper, two cans, an onion and an egg in a clear bag, then lifts the bag by its handle.">](https://github.com/peeyushkumarmisra/Physics-Aware-VLM-Packing) | [<img src="https://raw.githubusercontent.com/peeyushkumarmisra/VLA-Visual-Haptics/main/media/demo.gif" width="100%" alt="A robot arm squeezes and lifts a purple block, then drops it in the blue bin.">](https://github.com/peeyushkumarmisra/VLA-Visual-Haptics) |

## What I've built

<img src="assets/loop.png" width="100%" alt="One loop, five tripwires. AI proposes, physics checks, robot acts, sensors report. Packing, VLA, ten controllers, navigation security and the dissertation each guard one link.">

| Field | Project | Result |
|---|---|---|
| Manipulation | [**Physics-Aware VLM Packing**](https://github.com/peeyushkumarmisra/Physics-Aware-VLM-Packing)<br>Gemini plans the packing order, a physics check approves every placement, and a UR5e packs and lifts the bag. MuJoCo, Python | **8 of 8 orders packed**, nothing broken, 423 passing tests |
| Robot learning | [**Visual-Haptics VLA**](https://github.com/peeyushkumarmisra/VLA-Visual-Haptics)<br>A vision-language-action model that senses softness and weight by handling an object, then sorts it from a written instruction. PyTorch, ONNX Runtime, Gazebo | **81% success on unseen blocks**, zero wrong bins, trained on a 4 GB GPU |
| Control | [**Ten Controllers, One Broken Elbow**](https://github.com/peeyushkumarmisra/Fault-Tolerant-Controllers-Broken-Elbow)<br>PID, LQR, MPC, sliding mode, reinforcement learning and five more, benchmarked on an arm that loses its elbow mid-move, in a fast simulator I wrote. C++, Python, CasADi | **Planning beats tuning**: a planned recovery took eight controllers from 57 cm or more down to about 43 cm of deviation |
| Navigation | [**Autonomous Navigation Security**](https://github.com/peeyushkumarmisra/Autonomous-Navigation-Security)<br>An inspection robot that detects tampered machines and stops when its own wheels or gyro are faked. Nav2, Gazebo, C++ | **10 of 10 machines inspected** on every patrol, all four attacks on the robot caught in 5 to 15 s |
| State estimation | [**Physics-informed intrusion detection**](https://github.com/peeyushkumarmisra/Physics-Informed-Manipulator-IDS)<br>MSc dissertation. Detects tampered joint data on a 7-DOF KUKA iiwa by comparing it with the arm's physics. C++, ROS 2, Pinocchio | **All 6 attacks detected** in a Gazebo run, 25 ms on average, at 0.55% false positives |

Everything runs in the Gazebo and MuJoCo simulators, inside Docker.

## How I work

- **I measure before I choose.** I trained a grasping policy with reinforcement learning, tested it against my own script over 200 grasps, and kept the script because it was gentler on the groceries.
- **I write down why.** Four of the five projects come with tests and written design decisions, and GitHub rebuilds and tests all five on every push.

## Earlier work

- Mechanical: [engineering models in Python](https://github.com/peeyushkumarmisra/Build-Visualisation-of-Mechanical-Formulae), including an Otto cycle, a two-link arm and drag on a cyclist
- Computer vision: [basketball dribble counter](https://github.com/peeyushkumarmisra/basketball_analysis), [text recognition in photos](https://github.com/peeyushkumarmisra/DrawingOnImage) and [marker tracking in video](https://github.com/peeyushkumarmisra/DrawingOnVideo)
- Machine learning services: [wafer fault detection](https://github.com/peeyushkumarmisra/Wafer-Fault-Detection) and [credit default prediction](https://github.com/peeyushkumarmisra/Credit-Card-Default-Prediction), each a Flask API in Docker

## Tools

C++17 · Python · ROS 2 · Nav2 · Gazebo · MuJoCo · PyTorch · ONNX Runtime · OpenCV · Eigen · Pinocchio · Docker · MATLAB/Simulink

MSc Robotics, University of Bristol (Think Big Scholar) · BTech Mechanical Engineering, KIIT
