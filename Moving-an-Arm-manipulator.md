# Mindwave Setup Driver

Run the launch file and be sure pair your bluetooth usb dongle with your Ubuntu system, before run it, turn headset up and change your mac address  with the address of your Mindwave mobile headset:

```
$ roslaunch mindwave_driver bluetooth_start.launch addr:=your_mac_addres_of_mindwave
```
To move a robot you need to trigger the right signals in your mind to control a robot. 

- Meditation produces alpha waves (frequency range: 7.5-12.5 Hz)
- attention produces beta waves (frequency range: 12.5-30 Hz)

It will launch and run the node with a topic called `/mindwave`. This topic contains messages which are being published to see how meditation and concentration values are changing :

```
$ rostopic echo /mindwave
```

## Moving an Robot Arm Manipulator into Gazebo Simulator

For moving an arm, I have changed the Universal robot arm with the robotiq gripper to pick and place objects. Please install this forked repository.

```
$ cd catkin_ws/src
$ git clone https://github.com/stonescenter/universal_robot.git
$ git fetch origin ur_robotiq:ur_robotiq
$ git checkout ur_robotiq

```
Open other terminal and run:

```
$ roslaunch ur_gazebo ur10.launch limited:=true
```
Be sure you have launched the driver:

```
$ roslaunch mindwave_driver bluetooth_start.launch addr:=your_mac_addres_of_mindwave
```

To start the service node and move the arm with the "mindwave_teleop" package run: 

```
$ roslaunch mindwave_teleop start_demo_arm.launch 
```
Now you can use the mindwave headset to move the arm over a predefined trajectory to open/close the hand, raising more higher concentration and meditation than threshold values in `start_demo_arm.launch` file :

```
<launch>
  <!-- Start service node of execution of trajectories -->
  <include file="$(find mindwave_execute_trajectory)/launch/start_service.launch"/>

  <node pkg ="mindwave_teleop" type="reproduce_trajectory_node" name="reproduce_trajectory_node"
        output="screen">
     <param name="attention_threshold" value="50" type="int"/>
     <param name="meditation_threshold" value="80" type="int"/>
  </node>
</launch>

```

