JSON Command Reference (Simplified)

All commands are sent as JSON over UART or HTTP.

🚦 Torque Control
{"T":210,"cmd":0}   // torque OFF
{"T":210,"cmd":1}   // torque ON

🟥 Single Joint Control (Radians)
{"T":101,"joint":2,"rad":0.8,"spd":0,"acc":10}

🟦 All Joints (Radians)
{"T":102,
 "base":0,
 "shoulder":0.6,
 "elbow":1.2,
 "wrist":0,
 "roll":0,
 "hand":2.8,
 "spd":0,
 "acc":10}

🟩 Inverse Kinematics Control
Blocked (smooth path)
{"T":104,"x":235,"y":0,"z":220,"t":0,"r":0,"g":3.14,"spd":0.25}

Direct (no smoothing)
{"T":1041,"x":235,"y":0,"z":220,"t":0,"r":0,"g":3.14}

📡 Position Feedback
{"T":105}


Returns coordinates + all joint angles.