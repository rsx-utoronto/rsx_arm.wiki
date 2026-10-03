# Welcome!

Welcome to the RSX Arm subteam software/electrical wiki! If you're looking for mech-related details, find the mech wiki here: https://lively-femur-43e.notion.site/RSX-Arm-Wiki-23bbd18d9e7580f89113d26c25855329

# Getting Started
If this is your first time here and you haven't cloned the repo yet, follow the instructions in the README.md in the root folder of the repo.
After you've followed the instructions up to the "IK Setup" section, you can start working on code in your own branch as per the "Git Rules" page of the wiki, but keep in mind the following things:

* Assuming you've successfully run the humble-setup.sh script, you should run the following command when you open a new terminal, which makes sure you have 
ROS 2 as well as the arm_env Python environment sourced:
```bash
workon_arm
```
* After you've edited any non-Python code, it will likely need to be rebuilt, so run the following command:
```bash
build_arm
```
**IMPORTANT:** The `build_arm` command calls `colcon build`, but it makes sure to do so in the workspace root directory. DO NOT run `colcon build` from other directories, unless you want to have a bad time! ROS 2 may not know which version of your code to run!

If you must, switch to your workspace root with `cd ~/arm_ros2_ws`, and run something along the lines of:
```bash
colcon build --packages-select <package_name> --symlink-install
```