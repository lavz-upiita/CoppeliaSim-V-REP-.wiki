This tutorial shows how to communicate CoppeliaSim and Simulink through [ROSInterface](https://www.coppeliarobotics.com/helpFiles/en/rosInterf.htm), controlling a simple inverted pendulum. 

## Considerations
For this tutorial, CoppeliaSim V4.1.0 and MATLAB R2020b were used running on Ubuntu 20.04``. The CoppeliaSim root directory (where the file **coppeliaSim.sh** is located) will be represented as CS_ROOT.

## Download necessary files
CoppeliaSim [scene](https://github.com/lavz-upiita/CoppeliaSim-V-REP-/raw/master/scenes/InvertedPendulum.ttt) and Simulink [model](https://github.com/lavz-upiita/CoppeliaSim-V-REP-/raw/master/scenes/PID_Pendulum_ROS.slx).

## Open CoppeliaSim
To communicate through ROS messages CoppeliaSim must load **ROSInterface** at launch, for this to happen, the ROS master node must be running before launch CoppeliaSim. Follow the next instructions:
1. Open a terminal and start the ROS master node

`$ roscore`

2. Open a new terminal open the CoppeliaSim application

`$ cd CS_ROOT && ./coppeliaSim.sh`