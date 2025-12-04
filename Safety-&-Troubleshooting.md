Safety & Troubleshooting
⚠️ DO NOT:

Push joints past soft limits

Force joints when torque lock is ON

Set gripper below 1.1 rad

Send large IK jumps using T=1041

Common Fixes
Arm unresponsive

Send:

{"T":105}

Arm fighting your movement

Torque is ON — turn it off:

{"T":210,"cmd":0}

Servo jitter

Reduce spd or acc.