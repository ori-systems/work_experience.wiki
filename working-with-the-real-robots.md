# Working with the real robots

## Prerequisite
Install dependencies:
```sh
sudo apt-get install ros-noetic-hector-sensors-description
```

**Connect to _jackal-x_ WiFi network**

_Password_: <ask_for_password>

<br>

**Connect to the robot**

Jackal IP Addresses
https://oxfordrobotics.atlassian.net/wiki/spaces/platforms/pages/322043905/Jackal+refit+networking
```sh
ssh ori@<MVC_robot_ip_address>
Password: <ask_for_password>
```

Example for the _Jackal 4_:
```sh
ssh ori@10.0.4.3
```

You can do a quick test:
In the same terminal where you ssh the robot
```sh
rostopic pub /cmd_vel geometry_msgs/Twist -r 10 -- '[0.1, 0.0, 0.0]' '[0.0, 0.0, -0.0]'
```

<br>

**Configuring your base station (your PC)**

Edit your `.bashrc`
Add the following lines:

```sh
# Jackal
export ROS_MASTER_URI=http://<LLC_IP>:11311 
export ROS_IP=<your_IP>
```

Example for the _Jackal 4_:
```sh
export ROS_MASTER_URI=http://10.0.4.2:11311 
export ROS_IP=10.0.4.151 #this is my IP address
```

To find your IP address you can use the ifconfig command

Example:
In a terminal:
```sh
ifconfig
```

You should see something like this:
```
$ ifconfig
wlp0s20f3: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.0.4.151  netmask 255.255.255.0  broadcast 10.0.4.255
        inet6 fe80::56ac:5198:9c96:9247  prefixlen 64  scopeid 0x20<link>
        ether f0:9e:4a:b1:7f:ab  txqueuelen 1000  (Ethernet)
        RX packets 102284  bytes 115532205 (115.5 MB)
        RX errors 0  dropped 10  overruns 0  frame 0
        TX packets 33309  bytes 12044246 (12.0 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

Configuring your `/etc/hosts`
Edit your `/etc/hosts` and add:
```sh
<MVC_IP_ADDRESS> jackal-X-mvc
<LLC_IP_ADDRESS> cpr-jackal-10X-llc
```
Note that X is the Jackal number

Example for _Jackal 4_
```sh
10.0.4.3 jackal-4-mvc
10.0.4.2 cpr-jackal-104-llc
```

<br>
<br>

## Launching the lidar
In a terminal: MVC / robot - Start the 3D lidar
```sh
ssh ori@<MVC_robot_ip_address> 
roslaunch autoinspect_jackal_bringup sensors.launch
```
and in another terminal let's create a 2D laser scan from it by projecting the 3D point cloud onto a plane
```sh
ssh ori@<MVC_robot_ip_address> 
roslaunch autoinspect_jackal_bringup laserscan.launch laser_topic:=/front/scan
```

Default topic name: `/scan`

Example for _Jackal 4_
```sh
ssh ori@10.0.4.3
roslaunch autoinspect_jackal_bringup sensors.launch
````
followed by
```sh
ssh ori@10.0.4.3
roslaunch autoinspect_jackal_bringup laserscan.launch laser_topic:=/front/scan
```

Visualising the lidar
In a terminal on your local machine
```sh
rviz
```

You should see something like this:

<p align="center">
    <img src="https://github.com/ori-systems/work_experience/blob/main/assets/section_3/rviz_default.png" width=70% height=70%>
</p>

Add a `LaserScan` visualisation
Select the topic `/front/scan`
Set Fixed Frame: `base_link`

You should see something like this:

<p align="center">
    <img src="https://github.com/ori-systems/work_experience/blob/main/assets/section_3/rviz_laserscan.png" width=70% height=70%>
</p>

<br>
<br>

## Basic Mapping
You will need _5_ terminals open. Power up the robot and when the link light comes on, connect to the `Jackal-XXX-wlan` wireless network.

Build the map

Use _Terminal 1_ and _Terminal 2_ to start the 2D lidar and project into 2D as described above.

_Terminal 3_ : MVC - Run gmapping
```sh
ssh ori@<MVC_robot_ip_address> 
roslaunch jackal_navigation gmapping.launch config:=gmapping
```
 
Example for the _Jackal 4_
```sh
ssh ori@10.0.4.3
roslaunch jackal_navigation gmapping.launch config:=gmapping
```

_Terminal 4_ : Remote PC - Visualise
```sh
roslaunch autoinspect_jackal_bringup view_robot.launch
```
Add a _Map_ visualisation

You should see something like this:

<p align="center">
    <img src="https://github.com/ori-systems/work_experience/blob/main/assets/section_3/rviz_gmapping.png" width=70% height=70%>
</p>

Drive the robot around to build up a map using interactive markers in RViz.

_Note_: If Interactive markers not showing, run the following command in a terminal:

```sh
roslaunch interactive_marker_twist_server interactive_markers.launch
```


When the map seem to be ready...

_Terminal 4_ : MVC - Save the map
```sh
ssh ori@<MVC_robot_ip_address> 
cd /home/ori/maps
rosrun map_server map_saver
```

Once the map is saved, you can stop gmapping in _Terminal 2_, using _Ctrl+C_.

Navigate the map
_Terminal 1_ : MVC - Start the lidar
```sh
ssh ori@<MVC_robot_ip_address> 
roslaunch autoinspect_jackal_bringup sensors.launch
```

Example for _Jackal 4_
```sh
ssh ori@10.0.4.3
roslaunch autoinspect_jackal_bringup sensors.launch
```

_Terminal 2_ : MVC - Project the lidar into 2D
```sh
ssh ori@<MVC_robot_ip_address> 
roslaunch autoinspect_jackal_bringup laserscan.launch laser_topic:=/front/scan
```

Example for _Jackal 4_
```sh
ssh ori@10.0.4.3
roslaunch autoinspect_jackal_bringup laserscan.launch laser_topic:=/front/scan
```

_Terminal 3_ : MVC - Run AMCL
```sh
ssh ori@<MVC_robot_ip_address> 
roslaunch jackal_navigation amcl_demo.launch map_file:=/home/ori/maps/map.yaml
```

Example for _Jackal 4_
```sh
ssh ori@10.0.4.3
roslaunch jackal_navigation amcl_demo.launch map_file:=/home/ori/maps/map.yaml
```

_Terminal 4_ : Remote PC - Visualise and command autonomy
```sh
roslaunch autoinspect_jackal_description view_model.launch simulation:=false
```

If everything is working correctly, the saved map should appear with a cost map overlaid on top and the robot sitting somewhere.

You should see something like this:

<p align="center">
    <img src="https://github.com/ori-systems/work_experience/blob/main/assets/section_3/rviz_localization.png" width=70% height=70%>
</p>

Use the `2D Pose Estimate` command in RViz to click on the map and estimate where the robot is and initialise localisation.

Once localised, use the `2D Nav Goal` to tell the robot where to drive autonomously!!

<br>
<br>

## Let's play some more with the robot!

For the following exercises, we are going to use the methods found in `robot_control_class_jackal.py`

_IMPORTANT NOTE_: Remember, in order to be able to use the methods to control the robot, you will need to do two things:

1. Import the Python class contained in the `robot_control_class_jackal.py` file. You can do this with the following line (place it at the top of your program).
    ```py
    from robot_control_class_jackal import RobotControl
    ```

2. Create an object of the class in order to be able to call the methods. You can do this with the following line:
    ```py
    robotcontrol = RobotControl()
    ```

Now, you will be able to call the methods from this object, like this:
```py
robotcontrol.move_straight_time(necessary_parameters)
```

<br>
<br>

## Exercise 1

Inside the `~/work_experience_ws/src/robot_control` folder, create a new Python script named `control_jackal.py`. 

Open the `control_jackal.py` file and copy the following contents:

control_jackal.py

```py
from robot_control_class_jackal import RobotControl

robotcontrol = RobotControl()

robotcontrol.move_straight_time("forward", 0.3, 5)
robotcontrol.turn("clockwise", 0.3, 7)
```

Execute in a terminal:
```sh
cd ~/work_experience_ws/src/work_experience
cd robot_control
python control_jackal.py
```

<br>
<br>

## Section 2 but now on real robots

Now, you have the opportunity to try things from [Introduction to Jackal in Gazebo simulator](https://github.com/ori-systems/work_experience/wiki/introduction-to-jackal-in-gazebo-simulator) and [Jackal Navigation in Gazebo](https://github.com/ori-systems/work_experience/wiki/navigate-jackal-in-gazebo) on real robots. Have fun!