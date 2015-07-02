### Dependencies ###
In order to be able to run the nodes, it is necessary, at first, clone or install some packages:
* apt-get install libbluetooth-dev
* pip install pyserial
* pip install pybluez
* If you use python 2.7 install : pip install enum34

### Summary of set up ###
 
```
$ mkdir catkin_ws
$ cd catkin_ws
$ catkin_init_workspace
$ mkdir src
$ cd src 
$ git clone https://github.com/jacquelinekay/gsoc-ros-neural.git 
$ cd gsoc-ros-neural
$ source dev/setup.bash
$ catkin_make --pkg mindwave_driver mindwave_teleop install 
```
### Steps to run ###
I have created a demo a little demo. 

[![Controlled Robot a robot with your main](http://img.youtube.com/vi/yKUW4nC0fC4/0.jpg)](https://youtu.be/yKUW4nC0fC4)

The EEG headset I am using to analyze my brainwaves is the Neurosky Mindwave Mobile.

#### Mindwave Setup #### 

Run the preconfigured launch file and please be sure pair your bluetooth usb dongle before run and change it in launch file their `addr` of Mindwave headset:

```
<launch>
        <node name="mindwave" pkg="mindwave_driver" type="mindwave_node.py" 
       output="screen" required="true">
          <!-- please change address of your bluetooth -->
          <param name="addr" value="20:68:9D:70:CA:96" />
        </node>
</launch>
```
## Gazebo Simulator
I am working with virtual robots and need to install Gazebo. Open other terminal

```
$ sudo apt-get install ros-indigo-turtlebot-simulator
```
run a world in Gazebo
```
$ source /opt/ros/indigo/setup.bash
$ roslaunch turtlebot_gazebo turtlebot_world.launch
```

### Triggering Signals ###
To move a robot If I Concentrate the robot goes fordward, If I meditate the robot turn to left.

You need to trigger the right signals in your mind to control a robot. 

- Meditation produces alpha waves (frequency range: 7.5-12.5 Hz)
- attention produces beta waves (frequency range: 12.5-30 Hz)

Now you need to turn headset it and run launch file in other terminal:

```
$ roslaunch mindwave_driver bluetooth_start.launch
```

It will launch and run nodes with a topic called `/mindwave`. Then you need to start the teleoperation package to traduce your medittation and concentration values to angular and lineal velocities.

```
$ roslaunch mindwave_teleop turtle_teleop.launch
```

### Tunning threshold ###

If you want to adjust threshold levels you can change it in `turtle_teleop.launch` file. These values are to moving the robot, for example when you raise meditation_threshold values more higher than 70 the robot turns to left with a angular velocity of 1.5.   	

```
<node pkg="mindwave_teleop" type="turtlebot_teleop_mindwave.py" name="turtle_teleop_mindwave"  output="screen">
		<param name="scale_linear" value="0.5" type="double"/>
		<param name="scale_angular" value="1.5" type="double"/>
		<param name="meditation_threshold" value="70" type="int"/>
		<param name="attention_threshold" value="30" type="int"/>
		<remap from="turtle_teleop_mindwave/cmd_vel" to="cmd_vel_mux/input/teleop"/>
</node>

```