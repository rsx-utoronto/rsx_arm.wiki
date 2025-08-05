_This page was adapted from the README.md file in the arm folder of the rsx-rover repo, modified to be compatible with ROS2._ 

# Pre-Steps
- make sure the arm is connected to the CAN network 
    - RSX uses a CAN USB like [this](https://www.amazon.ca/DSD-TECH-Adapter-Hardware-Canable/dp/B0BQ5G3KLR?pd_rd_w=MVljX&content-id=amzn1.sym.03d0a222-babc-4fe5-b7df-e90dd70bc007&pf_rd_p=03d0a222-babc-4fe5-b7df-e90dd70bc007&pf_rd_r=8DTA2VFZT7G3QNVWZZQ3&pd_rd_wg=6qoEh&pd_rd_r=cea5c5e8-ec16-4a88-9ab4-614c6502759c&pd_rd_i=B0BQ5G3KLR)
- make sure the arm has enough power 
    - power supply capable of delivering at least 12V with a high current limit

# CAN Setup
To enable the CAN network, open a terminal and type the following (assuming you have the repository cloned)
### Terminal 1
``` bash
cd ~/arm_ros2_ws/src/rsx_arm/utils
./setup_can.sh
# Enter the password for your system
```

### Terminal 2 (Optional Step)
To read CAN messages on the bus, type the following on terminal:
``` bash
candump can0
```
If CAN is recieving CAN packets already, turn off and on the power supply again.

**Terminal 3 (for debugging)**
If the above command does not work, try sending a singular CAN packet on another terminal:
```bash
cansend can0 02050C80#FFFFFFFFFFFFFFFF
```

This is the message I usually prefer checking the candump with. If can connection is good, you should see the above message pop up in candump terminal

Once CAN network is enabled and you can see candump, go back to Terminal 1 again and type:

``` bash
build_arm
```

or alternatively, use the following commands:

``` bash
cd ~/arm_ros2_ws
colcon build
source /opt/ros2/jazzy/setup.bash
source install/setup.bash
```

### Terminal 1 (Joy Node Setup)

```bash
ros2 run joy joy_node
```

### Terminal 2 (Optional)
To check whether joy node is receiving inputs properly, run the following command:
```bash
ros2 topic echo /joy
```
Press any button on the controller to see if inputs are received properly.

**Launch files are still being worked on, but for now, the following works:**

### Terminals 3, 4 and 5 (or 4, 5 and 6)
Start up the following files:
1. The controller you would like to work with (either ```arm_controller``` or ```arm_keyboard_controller```)
```bash
ros2 run controller <your controller here>
```
2. The manual file
```bash
ros2 run manual manual
```

3. The safety file
```bash
ros2 run safety safety_node
```

### Terminal 6/7
Run CAN_recv node (before CAN_send)

```bash
ros2 run arm_can can_recv
```

### Terminal 7/8
Before proceeding further, make sure that all the angles that the arm thinks it are zero with:

``` bash
ros2 topic echo /arm_curr_pos
```

### Terminal 8/9
Now, run the CAN_send node and be ready at the e-stop:
```bash
ros2 run arm_can can_send
```
```bash