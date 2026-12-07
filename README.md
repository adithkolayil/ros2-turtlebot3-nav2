# Autonomous Mobile Robot Navigation using ROS 2 and Nav2

## 1. Project Overview

This project demonstrates autonomous navigation and obstacle avoidance using a simulated TurtleBot3 Waffle robot.

The robot operates in a Gazebo simulation environment using ROS 2 Jazzy and the Navigation2 (Nav2) stack. RViz2 is used for visualization, localization monitoring, and sending navigation goals.

## 2. Objectives

- Set up a TurtleBot3 robot in Gazebo.
- Integrate the ROS 2 Navigation2 stack.
- Configure and test robot localization using AMCL.
- Navigate autonomously to user-defined goals.
- Demonstrate obstacle detection and avoidance.
- Visualize robot movement, sensor data, and navigation paths in RViz2.

## 3. Software and Technologies

| Component | Technology |
|---|---|
| Operating System | Ubuntu 24.04 |
| Robotics Middleware | ROS 2 Jazzy |
| Simulation | Gazebo |
| Navigation | Nav2 |
| Visualization | RViz2 |
| Robot | TurtleBot3 Waffle |
| Programming / Tools | Python, Linux Terminal, Git |

## 4. System Architecture

The project uses the following ROS 2 components:

- **Gazebo:** Simulates the robot and environment.
- **Robot State Publisher:** Publishes robot transforms and description.
- **LiDAR:** Provides simulated laser scan measurements.
- **AMCL:** Estimates the robot's position on the map.
- **Nav2 Planner Server:** Computes a path to the navigation goal.
- **Nav2 Controller Server:** Controls the robot along the planned path.
- **RViz2:** Visualizes the map, robot, laser scan, transforms and navigation goals.

## 5. Installation

Install the required ROS 2 packages:

```bash
sudo apt update

sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup

sudo apt install 'ros-jazzy-nav2-minimal-tb*'
```

Source ROS 2:

```bash
source /opt/ros/jazzy/setup.bash
```

## 6. Launch Simulation

Launch the TurtleBot3 simulation with Gazebo and RViz2:

```bash
ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False
```

Wait for the simulation and navigation components to initialize.

## 7. Autonomous Navigation

1. Set the robot's initial pose in RViz2 using **2D Pose Estimate**.
2. Select **2D Goal Pose**.
3. Click and drag on the map to define a navigation goal.
4. Observe the planned path and robot movement in Gazebo.
5. Verify that the robot reaches the goal autonomously.

## 8. Obstacle Avoidance

Obstacle avoidance was tested by sending a navigation goal beyond an obstacle.

The robot successfully planned and followed a route around the obstacle to reach the destination.

## 9. Results

The following functionalities were successfully demonstrated:

- Gazebo simulation of TurtleBot3 Waffle.
- AMCL-based localization.
- Map and sensor visualization in RViz2.
- Autonomous navigation to a user-defined goal.
- Obstacle avoidance during navigation.

## 10. Future Improvements

- Test navigation in additional environments.
- Experiment with different Nav2 planner and controller parameters.
- Add custom waypoints and multi-goal navigation.
- Create a custom Gazebo world.
- Explore ROS 2 launch files and parameter configuration.

## 11. Author

Developed as a robotics software internship assignment.

---

**Status:** Core autonomous navigation and obstacle avoidance demonstrated successfully.

