# Jaco Demo
## 1. Update  j2n6s300_moveit_config
Jaco moveit configuration _kinova-ros/kinova_moveit/robot_configs/j2n6s300_moveit_config/config/j2n6s300.srdf_ should include finger tip links and joints to work properly.  
Model of updated config file is given below: 
```xml 
    <group name="arm">
        <chain base_link="root" tip_link="j2n6s300_end_effector" />
    </group>
    <group name="gripper">
        <link name="j2n6s300_link_finger_1" />
        <link name="j2n6s300_link_finger_2" />
        <link name="j2n6s300_link_finger_3" />
        <link name="j2n6s300_end_effector" />
        <link name="j2n6s300_link_finger_tip_1" />
        <link name="j2n6s300_link_finger_tip_2" />
        <link name="j2n6s300_link_finger_tip_3" />
        <joint name="j2n6s300_joint_finger_1" />
        <joint name="j2n6s300_joint_finger_2" />
        <joint name="j2n6s300_joint_finger_3" />
        <joint name="j2n6s300_joint_finger_tip_1" />
        <joint name="j2n6s300_joint_finger_tip_2" />
        <joint name="j2n6s300_joint_finger_tip_3" />
    </group>
```
## 2. Create configuration file: config/jaco_config.yaml
```yaml
# Planning group and link names
arm_group_name: "arm"
eef_name: "end_effector"
hand_group_name: "gripper"
hand_frame: "j2n6s300_end_effector"

# Poses
hand_open_pose: "Open"
hand_close_pose: "Close"
arm_home_pose: "Vertical"
```
Fill above details as given in kinova-ros/kinova_moveit/robot_configs/j2n6s300_moveit_config/config/j2n6s300.srdf.  
**Note:** All poses specified in jaco_config.yaml file should present in j2n6s300_moveit_config.  
## Run Demo
### Launch RVIZ and MTC
```bash
roslaunch jaco_demo jaco_demo.launch 
```
### Launch pick and place node
```bash
roslaunch jaco_demo jaco_pickplace.launch 
```
