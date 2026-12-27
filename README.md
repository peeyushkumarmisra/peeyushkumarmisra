<img src="assets/header.svg" width="100%" alt="Piyush Mishra, robotics engineer. One metal bird in three stages: copper with gears, green glowing code, then flying with a green glow. Born in Mechanics. Trained by Code. Becoming Autonomous.">

# Hi, I'm Piyush

I build robot arms and mobile robots in simulation with ROS 2, C++ and PyTorch. I started in mechanical engineering, then did an MSc in Robotics at the University of Bristol as a Think Big Scholar. I live in India and I'm open to robotics engineer roles.

## Main projects

| Field | Project | What it does | Result |
|---|---|---|---|
| State estimation | [physics-informed-manipulator-ids](https://github.com/peeyushkumarmisra/physics-informed-manipulator-ids) | My MSc dissertation. It spots tampered joint data on a 7-DOF KUKA iiwa by comparing it with the arm's physics. | **All 6 attacks caught** within 20 to 30 ms in one run, with 0.55% false positives |
| Robot learning | [VLA-Visual-Haptics](https://github.com/peeyushkumarmisra/VLA-Visual-Haptics) | An arm squeezes and lifts a block to tell if it is soft or heavy, then sorts it by a written instruction. | **26 of 32 new blocks sorted**, none in a wrong bin |
| Manipulation | [Physics-Aware-VLM-Packing](https://github.com/peeyushkumarmisra/Physics-Aware-VLM-Packing) | An arm packs groceries into a soft bag without crushing the eggs. Gemini picks the order, and a physics check can refuse it. | **8 of 8 orders packed** when Gemini could plan again, 5 of 8 with its first plans. Nothing broke |
| Navigation | [autonomous-navigation-security](https://github.com/peeyushkumarmisra/autonomous-navigation-security) | An inspection robot patrols a factory, checks each machine for tampered data, and stops when its own wheels or gyro are faked. | **10 of 10 machines visited**, 2% of honest visits wrongly flagged, all four wheel and gyro attacks caught after 5 to 15 s |
| Control | [fault-tolerant-controllers-broken-elbow](https://github.com/peeyushkumarmisra/fault-tolerant-controllers-broken-elbow) | Ten controllers try to save the same arm when its elbow dies mid-move. | **Nearly a tie**, 43.0 to 43.4 cm of average stray. Planning the rescue mattered far more than the controller |

All of these run in simulation.

## See two of them run

| Packing groceries, 12x speed | Sorting a block by its weight |
|---|---|
| [<img src="assets/packing.gif" width="100%" alt="A robot arm places toilet paper, two cans, an onion and an egg in a clear bag, then lifts the bag by its handle.">](https://github.com/peeyushkumarmisra/Physics-Aware-VLM-Packing) | [<img src="https://raw.githubusercontent.com/peeyushkumarmisra/VLA-Visual-Haptics/main/media/demo.gif" width="100%" alt="A robot arm squeezes and lifts a purple block, then drops it in the blue bin.">](https://github.com/peeyushkumarmisra/VLA-Visual-Haptics) |

## Earlier work

- Mechanical: [engineering models in Python](https://github.com/peeyushkumarmisra/Build-Visualisation-of-Mechanical-Formulae), such as an Otto cycle, a two-link arm and drag on a cyclist
- Computer vision: [counting basketball dribbles](https://github.com/peeyushkumarmisra/basketball_analysis), [reading text in photos](https://github.com/peeyushkumarmisra/DrawingOnImage) and [tracking dots in a video](https://github.com/peeyushkumarmisra/DrawingOnVideo)
- Machine learning services: [faulty wafer detection](https://github.com/peeyushkumarmisra/Wafer-Fault-Detection) and [credit default prediction](https://github.com/peeyushkumarmisra/Credit-Card-Default-Prediction), each a Flask app in Docker
- MSc coursework without a repo: an arm that learnt to write the letter G from demonstrations, and a heading sensor on an 8-bit microcontroller (team of four)

## Stack

C++17 · Python · ROS 2 · Nav2 · Gazebo · MuJoCo · PyTorch · ONNX Runtime · OpenCV · Eigen · Pinocchio · Docker · MATLAB/Simulink

## Connect

[LinkedIn](https://www.linkedin.com/in/pkm29)
