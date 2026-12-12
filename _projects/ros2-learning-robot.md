---
layout: project
project-url: https://github.com/qm286/ros2-learning-robot
title: ROS2 Mobile Robot — Odometry and Motor Control
year: June 2026 - Present
order: 2
excerpt: "A differential-drive robot built to learn motion control and sensing on ROS2 Jazzy and a Raspberry Pi 5. Python nodes combine wheel encoders and an IMU into odometry, and a PID controller drives the wheels, all debugged against real hardware logs."
project-image: assets/images/projects/ros2-learning-robot/thumb1.jpg
thumbnails:
  - assets/images/projects/ros2-learning-robot/thumb1.jpg
  - assets/images/projects/ros2-learning-robot/thumb2.jpg
  - assets/images/projects/ros2-learning-robot/thumb3.jpg
images:
  - src: assets/images/projects/ros2-learning-robot/thumb1.jpg
  - src: assets/images/projects/ros2-learning-robot/thumb2.jpg
  - src: assets/images/projects/ros2-learning-robot/thumb3.jpg
tags: [ROS2, Python, Raspberry Pi, IMU, Wheel Odometry, PID Control, I2C, GPIO, Differential Drive, Sensor Fusion]
comments: true
---
- **What it is and who it is for:** a learning robot I built to understand how a mobile robot senses and moves, using ROS2 Jazzy on a Raspberry Pi 5 (Ubuntu Server 24.04). Modular Python nodes: `imu_node`, `odom_node`, `motor_driver_node`.
- **Result:** wheel encoders and a BNO055 IMU are combined with a complementary filter into `/odom` and the `odom→base_link` transform, verified on hardware at 20 Hz with heading and twist conventions matching REP-103. A PID controller with a TB6612FNG driver regulates wheel speed.
- **Debugging with data:** a stutter in the wheels, traced in the logs to encoder quantization (the speed reading moves in steps of one tick per 20 ms), was fixed by filtering the measurement instead of retuning the gain. Raising the IMU 10 cm above the chassis cut motor-induced magnetometer noise by 83.7% on average over three runs.
- **Stack:** ROS2 Jazzy, Python, Raspberry Pi 5, BNO055 (I2C, non-default address 0x29), quadrature encoders (223 ticks/rev), gpiozero/lgpio. Source: [github.com/qm286/ros2-learning-robot](https://github.com/qm286/ros2-learning-robot).
