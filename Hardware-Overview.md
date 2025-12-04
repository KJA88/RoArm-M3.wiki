Hardware Overview

This page summarizes the mechanical and electrical specifications of the RoArm-M3 / M3-Pro needed for programming and IK.

📐 Joint Layout

The arm uses 6 actuated joints:

Base (J1) – rotation left/right

Shoulder (J2) – up/down

Elbow (J3) – forward/backward

Wrist Pitch (J4) – up/down

Wrist Roll (J5) – rotation

Gripper (J6) – open/close

Actuators are digital servos controlled internally through JSON commands.

📏 Dimensions

(These are Waveshare’s standard dimensions, useful for IK.)

Reach: ~350 mm

Height from base: ~200 mm

Base rotation: ±180°

⚡ Communication Interfaces

USB-C → UART @ 115200 baud

Wi-Fi API (optional)

ESP-NOW (optional)

🧠 Control Modes

Joint angle (radians or degrees)

Inverse kinematics (XYZT)

Mission file playback

Continuous/manual mode