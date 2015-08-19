#### Mindwave Setup Driver #### 

Run the launch file and be sure pair your bluetooth usb dongle with your Ubunto before run and change by your mac address of Mindwave Mobile headset:

```
$ roslaunch mindwave_driver bluetooth_start.launch addr:=20:68:9D:70:CA:96
```
To move a robot you need to trigger the right signals in your mind to control a robot. 

- Meditation produces alpha waves (frequency range: 7.5-12.5 Hz)
- attention produces beta waves (frequency range: 12.5-30 Hz)

Now turn headset up and run launch file in other terminal with the address of you Mindwave mobile:

```
$ roslaunch mindwave_driver bluetooth_start.launch addr:=20:68:9D:70:CA:96
```

It will launch and run nodes with a topic called `/mindwave`. It is important this message are published to see run:

```
$ rostopic echo /mindwave
```

# Moving an Robot Arm Manipulator into Gazebo Simulator
To move an arm, I have changed the Universal robot arm with a gripper to pick and place objects. Please install this forked repository.

```
$ git clone https://github.com/stonescenter/universal_robot.git
```
Open other terminal and run:

```
$ roslaunch ur_gazebo ur10.launch limited:=true
```
Be sure you have launched the driver
```
$ roslaunch mindwave_driver bluetooth_start.launch addr:=your_mac_addres_of_mindwave
```

To start the service node and to move arm with the "mindwave_teleop" package. 

```
$ roslaunch mindwave_teleop start_demo_arm.launch 
```
Now you can use the mindwave headset to move a robot arm over a trajectory and open/close the hand raising the correct concentration and meditation with threshold values of the `start_demo_arm.launch` file :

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

