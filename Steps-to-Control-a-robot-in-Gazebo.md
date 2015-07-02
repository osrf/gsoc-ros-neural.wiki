# gsoc-ros-neural
Repository for the GSOC 2015 Neural Interfaces for ROS project, sponsored by OSRF.

### Student Info ###
* Student Name: Steve Ataucuri Cruz
* Organization: Open Source Robotics Foundation
* Mentor's name: Jackie Kay, Esteve Fernandez
* Project title: Neural Interfaces for ROS/Gazebo project
* Project link: http://www.google-melange.com/gsoc/project/details/google/gsoc2015/stonescenter/5878405773918208
* Additional information: stonescenter.wordpress.com
* Wiki page: You can see additional info at [Wiki](https://github.com/jacquelinekay/gsoc-ros-neural/wiki/GSoC-2015-Steve-Ataucuri)

### What is this repository for? ###
  
The main goal of this project is create a ros package, driver plugin library and virtual sensors to be used into Gazebo context which will be able to communicate with The Mindwave device to ROS 

#### Dependencies ####
In order to be able to run the nodes, it is necessary, at first, clone or install some packages:
* apt-get install libbluetooth-dev
* pip install pyserial
* pip install pybluez
* If you use python 2.7 install : pip install enum34

### What contain folders? ###

* **mindwave_driver:** driver of Mindwave and files of the node
* **mindwave_teleop:** package to start teleop the turtlebot robot into Gazebo
* **mindwave_msgs:** a share ros message to nodes

#### Summary of set up ####
 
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

## Mindwave Setup 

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
## Gazebo simulator
I am working with virtual robots and need to install Gazebo. Open other terminal

```
$ sudo apt-get install ros-indigo-turtlebot-simulator
```
run a world in Gazebo
```
$ source /opt/ros/indigo/setup.bash
$ roslaunch turtlebot_gazebo turtlebot_world.launch
```

## Triggering Signals 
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




### Contacts ###

Steve Ataucuri: lord.ataucuri@ucsp.edu.pe
