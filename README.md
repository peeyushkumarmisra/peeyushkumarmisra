<img src="assets/header.svg" width="100%" alt="Piyush Mishra, robotics engineer. One metal bird in three stages: copper with gears, green glowing code, then flying with a green glow. Born in Mechanics. Trained by Code. Becoming Autonomous.">

# Hi, I'm Piyush

I build robots that check an AI model's decision against physics before the motors move. I work in ROS 2, C++ and PyTorch, mostly on robot arms and mobile robots in simulation.

I trained as a mechanical engineer, then took an MSc in Robotics at the University of Bristol as a Think Big Scholar.

**Hiring for robotics, Physical AI, perception or control? [Message me on LinkedIn](https://www.linkedin.com/in/pkm29).** I'm based in India and available immediately.

## Two robots at work

| Gemini plans, physics approves, the arm packs | A VLA model sorts blocks by feel |
|---|---|
| [<img src="assets/packing.gif" width="100%" alt="A robot arm places toilet paper, two cans, an onion and an egg in a clear bag, then lifts the bag by its handle.">](https://github.com/peeyushkumarmisra/Physics-Aware-VLM-Packing) | [<img src="https://raw.githubusercontent.com/peeyushkumarmisra/VLA-Visual-Haptics/main/media/demo.gif" width="100%" alt="A robot arm squeezes and lifts a purple block, then drops it in the blue bin.">](https://github.com/peeyushkumarmisra/VLA-Visual-Haptics) |

## Main projects

| Field | Project | What it does | Result |
|---|---|---|---|
| State estimation | [physics-informed-manipulator-ids](https://github.com/peeyushkumarmisra/physics-informed-manipulator-ids) | MSc dissertation. Detects tampered joint data on a 7-DOF KUKA iiwa by comparing it with the arm's physics. | **All 6 attacks detected** within 20 to 30 ms in the test run, 0.55% false positives |
| Robot learning | [VLA-Visual-Haptics](https://github.com/peeyushkumarmisra/VLA-Visual-Haptics) | A vision-language-action model senses softness and weight by handling a block, then sorts it from a written instruction. | **81% success** on unseen blocks, zero wrong bins, trained on a 4 GB GPU |
| Manipulation | [Physics-Aware-VLM-Packing](https://github.com/peeyushkumarmisra/Physics-Aware-VLM-Packing) | Gemini plans the packing order, a physics check approves every placement, and a UR5e packs the bag. | **8 of 8 orders completed**, up from 5, once refusals went back to Gemini. Nothing broken |
| Navigation | [autonomous-navigation-security](https://github.com/peeyushkumarmisra/autonomous-navigation-security) | An inspection robot detects tampered machines and stops when its own wheels or gyro are faked. | **10 of 10 machines inspected**, 2% false alarms, all four attacks on the robot caught within 15 s |
| Control | [fault-tolerant-controllers-broken-elbow](https://github.com/peeyushkumarmisra/fault-tolerant-controllers-broken-elbow) | Ten controllers, from PID to reinforcement learning, benchmarked on an arm that loses its elbow mid-move. | **Planning beats tuning**: a planned recovery took eight controllers to about 43 cm of deviation, from 57 cm or more |

## Earlier work

- Mechanical: [engineering models in Python](https://github.com/peeyushkumarmisra/Build-Visualisation-of-Mechanical-Formulae), including an Otto cycle, a two-link arm and drag on a cyclist
- Computer vision: [basketball dribble counter](https://github.com/peeyushkumarmisra/basketball_analysis), [text recognition in photos](https://github.com/peeyushkumarmisra/DrawingOnImage) and [marker tracking in video](https://github.com/peeyushkumarmisra/DrawingOnVideo)
- Machine learning services: [wafer fault detection](https://github.com/peeyushkumarmisra/Wafer-Fault-Detection) and [credit default prediction](https://github.com/peeyushkumarmisra/Credit-Card-Default-Prediction), each a Flask API in Docker
- MSc coursework: a two-link arm that learned to write from demonstrations, and a drift-free heading sensor on an 8-bit microcontroller (team of four)

## Tools

C++17 · Python · ROS 2 · Nav2 · Gazebo · MuJoCo · PyTorch · ONNX Runtime · OpenCV · Eigen · Pinocchio · Docker · MATLAB/Simulink
