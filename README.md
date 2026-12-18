<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Vitthal Seth: Robotics, Reinforcement Learning, Control"/>
</p>

<p align="center">
  I build robots that move: RL locomotion policies, nonlinear controllers on real hardware, and the
  perception and planning around them. Most of my work goes from simulation to a physical robot.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white"/>
  <img src="https://img.shields.io/badge/MuJoCo-0B3D91?style=flat-square"/>
  <img src="https://img.shields.io/badge/mjlab%20%2F%20MuJoCo--Warp-76B900?style=flat-square&logo=nvidia&logoColor=white"/>
  <img src="https://img.shields.io/badge/MATLAB%20%2F%20Simulink-E16737?style=flat-square&logo=mathworks&logoColor=white"/>
  <img src="https://img.shields.io/badge/C%2B%2B%20%2F%20Arduino-00979D?style=flat-square&logo=arduino&logoColor=white"/>
  <img src="https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white"/>
</p>

---

## ⭐ Featured projects

<table>
<!-- ───────────────────────── O1 ───────────────────────── -->
<tr>
<td width="46%" valign="top">
  <img src="assets/o1_cruise_10kg.gif" width="100%" alt="O1 policy at full speed carrying 10 kg"/>
  <img src="assets/o1_launch.gif" width="100%" alt="O1 launch from rest"/>
</td>
<td width="54%" valign="top">

### 🏁 Blind high-speed locomotion: policy O1
**Inter IIT Tech Meet 15.0 · xTerra Robotics** · team 1960

A single **blind, proprioceptive PPO policy** for the DHAV-Hy wheeled quadruped: 100 m dash from rest,
with payload, steering, slopes and obstacles. Trained from random weights through an
**11-stage curriculum chain** (≈7,300 iterations) in mjlab / MuJoCo-Warp.

- **6.36 m/s** steady sprint, **5.86 m/s with 10 kg** on board, no falls
- Survives **40 ms** sensor *and* actuation delay, and 250 N side pushes at 6 m/s (6/6)
- Mirror-equivariant MLP, 6-frame history, mean action std < 0.3
- **Selected for the real hardware run**

`PPO` `curriculum learning` `sim-to-real` `domain randomisation`

<sub>Team repo is private (competition). Clips: MuJoCo, real time.</sub>

</td>
</tr>

<!-- ───────────────────────── MentorPi ───────────────────────── -->
<tr>
<td width="54%" valign="top">

### 🚗 Sliding mode control on a real MentorPi
**[Sliding-Mode-Control-vs-MPC-on-MentorPi →](https://github.com/highdreameater/Sliding-Mode-Control-vs-MPC-on-MentorPi)**

Trajectory tracking and navigation on a physical Hiwonder MentorPi (Raspberry Pi 5, lidar, IMU) with ROS 2 Humble.

- Cartographer localisation on a saved map, **system identification** of delay, lag and skid
- Controllers head to head on hardware: **SMC, integral SMC, PID, feedback linearisation, Kanayama, MPC**
- Navigation layer: progress governor, **A\*** rejoin on a lidar grid, **CBF safety filter**, push recovery
- Mecanum strafe vs differential drive study with a plant fit to real runs

`ROS 2` `nonlinear control` `SLAM` `control barrier functions`

</td>
<td width="46%" valign="top">
  <img src="https://raw.githubusercontent.com/highdreameater/Sliding-Mode-Control-vs-MPC-on-MentorPi/HEAD/docs/figs/track_on_map.png" width="100%" alt="SMC, PID and FBL figure-8 runs on the Cartographer map"/>
</td>
</tr>

<!-- ───────────────────────── dawg_welding ───────────────────────── -->
<tr>
<td width="46%" valign="top">
  <img src="https://raw.githubusercontent.com/highdreameater/quadraped_with_arm_working/HEAD/docs/media/work_four_surfaces.gif" width="100%" alt="Force-controlled tracing on four surfaces"/>
</td>
<td width="54%" valign="top">

### 🦾 Legged mobile manipulator for surface work
**[quadraped_with_arm_working →](https://github.com/highdreameater/quadraped_with_arm_working)**

**Unitree Go2 + Z1 arm** in MuJoCo. It finds a job from an ArUco marker, walks there (stairs included),
measures a surface it has never seen and presses a tool on it at **5 N** along the normal.

- **4 / 4 surfaces in all 6 runs**, 91–100 % coverage, contact never lost
- Stance **whole-body control**: body moves 0.4 mm, tool tracks to 0.08 mm
- PPO fine-tune for walking with the arm: falls **3/30 → 0/30**, tilt 18° → 5°
- 0.8–1.8 cm localisation from odometry + depth-to-map matching

`WBC` `force control` `RL` `perception`

</td>
</tr>

<!-- ───────────────────────── Gesture teleop ───────────────────────── -->
<tr>
<td width="54%" valign="top">

### 🕺 Pose-controlled humanoid teleoperation
**[Gesture-mimic-teleoperation-DL-Hackathon →](https://github.com/highdreameater/Gesture-mimic-teleoperation-DL-Hackathon)**

**Hack60 (HCLTech × IIT Mandi), Robotics track.** Webcam body pose drives the **Unitree G1** humanoid in real time.

- MediaPipe → 22-DOF joint angles, streamed over ZMQ
- **Behavioural-cloning** arm brain trained on recorded gesture data
- Legs run a pre-trained **RL walking policy**, arms follow the operator

`imitation learning` `MediaPipe` `MuJoCo` `humanoids`

</td>
<td width="46%" valign="top">
  <img src="https://raw.githubusercontent.com/highdreameater/Gesture-mimic-teleoperation-DL-Hackathon/HEAD/elo.gif" width="100%" alt="G1 humanoid mirroring a webcam operator"/>
</td>
</tr>

<!-- ───────────────────────── Gen2Sim ───────────────────────── -->
<tr>
<td width="46%" valign="top" align="center">
  <img src="https://raw.githubusercontent.com/highdreameater/automated_3d_asset_generator/HEAD/assets/input/chair.png" width="70%" alt="Input photo for the image-to-simulation pipeline"/>
  <br/><sub>photo in → textured mesh + URDF → spawned in Gazebo</sub>
</td>
<td width="54%" valign="top">

### 🧊 Gen2Sim: one photo to a simulation asset
**[3D-Asset-Generation-Gen2Sim →](https://github.com/highdreameater/3D-Asset-Generation-Gen2Sim)** · [automated_3d_asset_generator](https://github.com/highdreameater/automated_3d_asset_generator)

Turns a single image of an object into a **simulation-ready 3D model** and spawns it in Gazebo.

- **StableFast3D** inference on a remote GPU, Blender post-processing
- Generates visual + collision meshes and **URDF**
- Randomisation engine (dirt, weathering) gives a new variant on every run
- FastAPI web dashboard for upload, progress and download

`generative 3D` `ROS 2 / Gazebo` `Blender` `sim assets`

</td>
</tr>

<!-- ───────────────────────── BMS ───────────────────────── -->
<tr>
<td width="54%" valign="top">

### 🔋 Battery monitoring and cell balancing
**[EE-302-Control-sys-proj →](https://github.com/highdreameater/EE-302-Control-sys-proj)**

Four-cell 18650 Li-ion **BMS** built and tested on hardware (Arduino Mega, ADS1115, DS18B20).

- **Passive** (switched 47 Ω) and **active** (switched-capacitor) balancing in one controller
- Alerts, latched faults, manual stop, mode select over serial
- MATLAB / Simulink model checked against logged hardware runs

`embedded` `power electronics` `Simulink` `hardware`

</td>
<td width="46%" valign="top">
  <img src="https://raw.githubusercontent.com/highdreameater/EE-302-Control-sys-proj/HEAD/1_Report/latex/figures/photo_hardware.jpg" width="100%" alt="BMS hardware"/>
</td>
</tr>

<!-- ───────────────────────── Civic ───────────────────────── -->
<tr>
<td width="46%" valign="top">

<img src="assets/civic_pipeline.svg" width="100%" alt="Civic complaint agent pipeline"/>

</td>
<td width="54%" valign="top">

### 🏛️ Agentic civic engagement
**[agentic-civic-engagement →](https://github.com/highdreameater/agentic-civic-engagement)**

A citizen films a civic problem; an **agent pipeline** turns it into a formal government complaint and follows it up.

- **smolagents** orchestrator over vision, routing, drafting and submission tools
- Issue, severity and location from multimodal AI; legal citations by semantic search
- **Browser agent** (Playwright) files on CPGRAMS; SLA-breach escalation scheduler
- Mobile app front end + FastAPI backend

`LLM agents` `RAG` `computer vision` `automation`

</td>
</tr>
</table>

---

<p align="center">
  <sub>📍 IIT Mandi, India</sub>
</p>
