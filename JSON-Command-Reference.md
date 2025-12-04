RoArm-M3 / M3-S — Full JSON Command Reference
Section 1 — Core Arm Control
1. Move Arm to Init Position
{"T":100}
2. Single Joint Control
{"T":101,"joint":J,"rad":ANGLE,"spd":S,"acc":A}
3. Full Joint IK Mode
{"T":102,"base":B,"shoulder":S,"elbow":E,"hand":H,"spd":S,"acc":A}
4. Single Axis IK Control
{"T":103,"axis":AXIS,"pos":VALUE,"spd":0.25}
5. IK Goal (Blocking)
{"T":104,"x":X,"y":Y,"z":Z,"t":T,"spd":0.25}
6. IK Direct (NonnBlocking)
{"T":1041,"x":X,"y":Y,"z":Z,"t":T}
Section 2 — Wrist / Gripper Control
7. Wrist / Gripper Angle Control
{"T":106,"cmd":ANGLE,"spd":S,"acc":A}
8. Gripper Torque
{"T":107,"tor":200}
Section 3 — Torque, Force, Safety
9. Torque Lock
{"T":210,"cmd":0}
{"T":210,"cmd":1}
10. Dynamic External Force Adaptation
{"T":112,"mode":1,"b":60,"s":110,"e":50,"t":50,"r":50,"g":50}
Section 4 — PID Tuning
11. Set Joint PID
{"T":108,"joint":J,"p":16,"i":0}
12. Reset All PID
{"T":109}
Section 5 — Feedback / Telemetry
13. Servo Angle Feedback
{"T":105}
Section 6 — WiFi / Network
14. Change WiFi Boot Mode
{"T":401,"cmd":0}
{"T":401,"cmd":1}
{"T":401,"cmd":2}
{"T":401,"cmd":3}
15. Query WiFi Info
{"T":405}
16. Stop WiFi
{"T":408}
Section 7 — ESP32 System Commands
17. Reboot ESP32
{"T":600}
18. Clear NVS
{"T":604}
19. Info / Telemetry Control
{"T":605,"cmd":0}
{"T":605,"cmd":1}
{"T":605,"cmd":2}