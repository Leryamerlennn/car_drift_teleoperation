# Drift Teleoperation in Gazebo + ROS 2

This project implements a **realistic car drifting simulation** in Gazebo using **ROS 2** with joystick-based teleoperation. It addresses the absence of native drift support for custom vehicles in Gazebo and provides a modular, reusable framework.

## 📌 Problem Addressed

Gazebo does **not** support realistic drifting or joystick teleoperation for custom car models out of the box.

Our goals:

- 🛠️ Develop a custom drift controller with joystick support  
- ⚙️ Modify physics for realistic drift behavior  
- 🚀 Launch the entire system from a single file  

## ✅ Features

- 🏎️ Audi car model integrated into Gazebo simulation  
- 🎮 Joystick control (tested with PS3-style controller)  
- 🌀 Realistic drifting via tuned mass, friction, and inertia  
- 📡 `CarStatus` node publishes real-time vehicle state  
- 🚀 Unified launch file starts all components  
- 📦 Easily adaptable to other car models or use cases  

## 🧩 Architecture

Gazebo ↔ ROS 2 Nodes  
├── Joystick Controller  
├── Drift Control Logic  
└── CarStatus Publisher  

## 📸 Demo


![Custom car](photo/car.png)
![Demo photo](photo/demo.png)

## 🔧 How to Launch

### 1. Clone the repository

```bash
git clone https://github.com/W1nchie/car_drift_teleoperation.git
cd car_drift_teleoperation
```

### 2. Build the workspace

```bash
colcon build
source install/setup.bash
```

### 3. Launch the simulation

```bash
ros2 launch car_drift_sim drift_teleop.launch.py
```

This starts:  
- The Gazebo simulation  
- Joystick controller node  
- Drift control logic  
- CarStatus node  

## 🎮 Joystick Setup

- ✔️ Tested with **PS3-style controllers**  
- ✅ Uses ROS 2 `joy` node  
- 🗺️ Joystick mapping is configured in the drift control node  

## 📈 Next Improvements

- Refine drifting physics (tire model, friction dynamics)  
- Add real-time car state visualization  
- Extend input support (e.g., steering wheel, Xbox controller)  

## 👥 Contributors

- [Valeria Neganova](https://github.com/Leryamerlennn)  
- [Nikolay Rostov](https://github.com/W1nchie)  
- [Andrew Krasnov](https://github.com/krasand)  

