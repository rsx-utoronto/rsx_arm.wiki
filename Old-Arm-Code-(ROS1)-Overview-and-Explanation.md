Page copied from the arm_ros2 repo created by Parm.

# ROS1 Arm File Paths

The old arm code can be found in the ros1 [rsx-rover](https://github.com/rsx-utoronto/rsx-rover) mega package.

Most of the arm code can be found within the following file path: rsx-rover/rover/arm/ros1. However, not all folders within it are useful and some crucial arm is shared with software so it can be found in different file paths. The following diagram should illustrate where arm code can be found:
![Arm Folder Strucutre in rsx-rover drawio](https://github.com/user-attachments/assets/ca19bcc4-afd2-4a60-9f03-723ad1e785c6)

# ROS1 Arm Node Architecture
![Current Arm Ros Node Architecture drawio](https://github.com/user-attachments/assets/51fb3b2a-c8ec-4fac-919b-7bc687c0719b)


## Standard 6-DoF Nodes

### Arm_Controller
File Path: [rover/arm/ros1/Controller/arm_controller.py](https://github.com/rsx-utoronto/rsx-rover/blob/master/rover/arm/ros1/Controller/arm_controller.py)

The `Arm_Controller` node translates inputs from the `/arm/joy` topic to the `/arm_inputs` topic and controls the "state" (think state machine state) the arm is in. `/arm/joy` inputs are only translated if the arm is in the proper state to do so. The data type that `/arm_inputs` is can be found at the following path: [msg/ArmInputs.msg](https://github.com/rsx-utoronto/rsx-rover/blob/master/msg/ArmInputs.msg). The topic translation was a design choice made by me (Parm) to allow for mode code readability — it's easier to figure out what a joy input if the value you're reading reflects the name of the button instead of an arbitrary value in a list. I sort of regret this decision because it adds unnecessary overhead and complexity to the system. I leave it up to future arm software members to decide to keep or remove this design choice in the future.

### arm_keyboard_controller
File Path: [rover/arm/ros1/Controller/arm_keyboard_controller.py](https://github.com/rsx-utoronto/rsx-rover/blob/master/rover/arm/ros1/Controller/arm_keyboard_controller.py)

`arm_keyboard_controller` function almost identically to the `Arm_Controller` node. The only difference is that it directly reads keyboard inputs instead of subscribing to the `/arm/joy` topic. For the future, it might be better to make `arm_keyboard_controller` publish to `/arm/joy` so that it replaces the `joy` node instead of both the `joy` and `Arm_Controller` nodes. That would allow for more re-use of existing code. 

### CAN_recv
File Path: [rover/arm/ros1/CAN/CAN_recv.py](https://github.com/rsx-utoronto/rsx-rover/blob/master/rover/arm/ros1/CAN/CAN_recv.py)

### CAN_send
File Path: [rover/arm/ros1/CAN/CAN_send.py](https://github.com/rsx-utoronto/rsx-rover/blob/master/rover/arm/ros1/CAN/CAN_send.py)

### Arm_Safety
File Path: [rover/arm/ros1/safety/safety.py](https://github.com/rsx-utoronto/rsx-rover/blob/master/rover/arm/ros1/safety/safety.py)

### Arm_Manual
File Path: [rover/arm/ros1/manual/manual.py](https://github.com/rsx-utoronto/rsx-rover/blob/master/rover/arm/ros1/manual/manual.py)

### arm_inverse_kinematics
File Path: [rsx-rover/rover/arm/ros1/IK/arm_inverse_kinematics.py](https://github.com/rsx-utoronto/rsx-rover/blob/master/rover/arm/ros1/IK/arm_inverse_kinematics.py)

### arm_viz
File Path: [rover/arm/ros1/Visualization/arm_viz.py](https://github.com/rsx-utoronto/rsx-rover/blob/master/rover/arm/ros1/Visualization/arm_viz.py)

## Arm-Sci Nodes
![Current Arm-Sci Ros Node Architecture drawio](https://github.com/user-attachments/assets/fa6a2973-e851-445b-bed9-ce27ed6dd8de)

The only ros node difference between the 6-dof arm and arm-sci arm is that Arm_Sci replaces manual and arm_inverse_kinematics.

### arm_sci
File Path: [rover/arm/ros1/IK/arm_sci.py](https://github.com/rsx-utoronto/rsx-rover/blob/master/rover/arm/ros1/IK/arm_sci.py)