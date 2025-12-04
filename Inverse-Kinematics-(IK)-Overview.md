## 📐 Custom Kinematics & High-Level Motion Control

A major part of this project is the development of a complete mathematical kinematics layer for the RoArm-M3, enabling precise, programmable, and safe 6-DOF motion.

### **Forward Kinematics (FK)**
Implemented a full FK model using formal **Denavit–Hartenberg (D-H) parameters** to describe each link transformation.  
This provides accurate computation of the end-effector pose (position + orientation) from any joint configuration and is used as the ground truth for validating IK results.

### **Numerical Inverse Kinematics (IK)**
Developed a custom numerical IK solver built on **SciPy’s `least_squares`**.  
This solver maps desired Cartesian coordinates back into joint space, handling the nonlinear nature of the arm's geometry while respecting physical constraints.

### **Joint Limit Enforcement & Safety**
The IK system incorporates:
- per-joint soft limits  
- singularity avoidance  
- collision-safe ranges  
- configurable target tolerances  

ensuring that generated trajectories remain mechanically safe for the servos and linkages.

### **Verification Pipeline**
FK and IK operate in a closed loop:  
1. IK generates joint angles.  
2. FK recomputes expected XYZ.  
3. Error is minimized iteratively until the solution converges.  
