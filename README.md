cat <<EOL > README.md
# MyArmando Robot Simulation

This repository contains the **MyArmando robot project** for simulation, visualization, and control using **ROS2 Humble**. It includes URDF files, meshes, Gazebo simulation, and RViz visualization.


##  Project Overview

- **Robot type:** Modular robotic arm with multiple joints and a gripper mechanism.
- **Purpose:** Simulate robotic movements and test different controllers in a virtual environment.

##  Setup Instructions

1. **Clone the repository** into your ROS2 workspace:  

cd ~/ros2_ws/src
git clone https://github.com/Abdulmohaimen-gm/HW1.git 

2. **Build the workspace:** 

cd ~/ros2_ws
colcon build


3. **Source the setup script:** 

source install/setup.bash

---

##  How to Run

### **1. Visualize in RViz**
- Default visualization (without Gazebo simulation):

ros2 launch armando_description armando_display.launch.py use_sim:=false


- Visualization alongside Gazebo simulation:

ros2 launch armando_description armando_display.launch.py use_sim:=true


> In RViz, you can switch between mesh and collision views.

---

### **2. Run Gazebo Simulation**
 Launch the simulation with the desired controller:

ros2 launch armando_gazebo armando_world.launch.py controller_type:=position
ros2 launch armando_gazebo armando_world.launch.py controller_type:=trajectory


### **3. Start Controllers**
- Run position or trajectory controllers using:


ros2 launch armando_controller arm_controller.launch.py controller_type:=position
ros2 launch armando_controller arm_controller.launch.py controller_type:=trajectory


