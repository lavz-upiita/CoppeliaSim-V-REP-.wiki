This tutorial shows how to communicate CoppeliaSim and Simulink through [ROSInterface](https://www.coppeliarobotics.com/helpFiles/en/rosInterf.htm), controlling a simple inverted pendulum. 

## Considerations
For this tutorial, CoppeliaSim V4.1.0 and MATLAB R2020b (ROS toolbox required) were used (running on Ubuntu 20.04). The CoppeliaSim root directory (where the file **coppeliaSim.sh** is located) will be represented as CS_ROOT.

## Download necessary files
CoppeliaSim [scene](https://github.com/lavz-upiita/CoppeliaSim-V-REP-/raw/master/scenes/InvertedPendulum.ttt) and Simulink [model](https://github.com/lavz-upiita/CoppeliaSim-V-REP-/raw/master/scenes/PID_Pendulum_ROS.slx).

## Open CoppeliaSim
To communicate through ROS messages CoppeliaSim must load **ROSInterface** at launch, for this to happen, the ROS master node must be running before launch CoppeliaSim. Follow the next instructions:
1. Open a terminal and start the ROS master node

`$ roscore`

2. Open a new terminal open the CoppeliaSim application

`$ cd CS_ROOT && ./coppeliaSim.sh`

## Explaining the Simulink model
The Simulink model is shown in the following image, the most important blocks (for this tutorial) are the ones that allow the communication with ROS (they can be found on ROS Toolbox); there is one block for subscribing to a topic and there is another to publish a topic, notice that data conversion is required.
![](https://raw.githubusercontent.com/lavz-upiita/WikiImages/master/WikiImages/CS_ROS_SMLK/ROS_SMLK_1.png)

This model receives the angular position of the pendulum through the topic _q_ and the angular velocity through the topic _dq_ ; also it sends the necessary torque to move the pendulum through the topic _u_. The remaining blocks are used to compute the control law and plot signals.
