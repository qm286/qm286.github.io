---
layout: project
year: May 2022 - August 2024
title: Autonomous Turret Robot — High School Competition
order: 3
excerpt: "A competition robot that drives autonomously and aims a pan/tilt turret to shoot balls. I wrote firmware, designed a 2-layer breakout-shield PCB, and led a three-student sub-team that cut the build from about three months to one."
project-url:
project-image: assets/images/projects/highschool-robotics/thumb1.jpg
thumbnails:
  - assets/images/projects/highschool-robotics/thumb1.jpg
  - assets/images/projects/highschool-robotics/thumb2.jpg
  - assets/images/projects/highschool-robotics/thumb3.jpg
images:
  - src: assets/images/projects/highschool-robotics/detail-1.jpg
  - src: assets/images/projects/highschool-robotics/detail-2.jpg
  - src: assets/images/projects/highschool-robotics/detail-3.jpg
  - src: assets/images/projects/highschool-robotics/detail-4.jpg
  - src: assets/images/projects/highschool-robotics/detail-5.jpg
  - src: assets/images/projects/highschool-robotics/detail-6.jpg
tags: [Embedded Firmware, Robotics, STM32, Arduino, IMU, PID Control, PCB Design, 3D Printing, Sensors, Prototyping]
comments: true
short_title: Autonomous Turret Robot
card_image: assets/images/projects/highschool-robotics/detail-1.jpg
result: "Competition robot with a 180° pan / 90° tilt turret. I led 3 students and cut the build from <b>~3 months to ~1</b>; my 2-layer Altium PCB cut prototype wiring time by <b>~50%</b>."
chips: [STM32, Arduino Mega, Altium, MPU6050]
did:
  - "Wrote timer/counter registers directly to generate PWM for motor and stepper drivers."
  - "Read an MPU6050 over I2C (50 Hz) and tuned a PID loop for drift-free driving."
lead: "A high-school competition robot that drives autonomously and aims a pan/tilt turret to shoot balls."
summary:
  what: "A competition robot that drives itself and aims a turret."
  did: "Wrote firmware, tuned PID, designed a 2-layer Altium shield PCB, 3D-printed the turret, and led a 3-student sub-team."
  result: "Build time cut from <b>~3 months to ~1</b>; prototype wiring time cut <b>~50%</b>."
---
### Details

- **Result:** the robot drove its chassis autonomously and swept a turret (180° pan, 90° tilt) that shot balls through a motor-driven wheel mechanism. I led the three-student sub-team that shortened the build from about three months to about one month.
- **Firmware:** on Arduino Mega and STM32, I read an MPU6050 IMU over I2C (50 Hz) and remote-controller data over SPI, tuned a PID loop for drift-free drivetrain motion, and wrote timer/counter registers directly to generate PWM for the motor drivers and the stepper driver. I also rewrote MPU6050 registers over I2C to change its sample rate.
- **Hardware:** I designed a 2-layer Altium PCB shield with I2C/UART/SPI ports that cut prototype wiring time by about 50%, 3D-printed the turret and shooter parts in Fusion 360, and organized the wiring harness to isolate motor-induced noise.
