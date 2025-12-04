Inverse Kinematics (IK) Overview

This project uses Python + SciPy to solve for joint values given target XYZ positions.

IK Method Used

Algorithm: least_squares
Objective function:

FK(joints) → target position
minimize || FK(joints) - XYZ_target ||


J5 + J6 currently fixed to simplify the solution.

Joint Limits Applied

J1: −3.0 → +3.0

J2: −1.8 → +1.8

J3: −0.4 → +2.15

J4: −2.0 → +2.0

Future Goals

Full 6-DOF IK

Orientation solving

Collision avoidance

Path planning (Bezier, RRT, etc.)