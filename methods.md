# Methods

A method in Python is defined by a def statement. The general syntax looks like this:

```py
def mymethod():
    print ("Python")
```

**Calling a method**

In order to call a method, you just have to specify the name of the method, followed by the open and close parentheses. Check the example below:


```py
def mymethod():
    print ("The method mymethod() has been called")
    
mymethod()

```

**Method parameters**

Parameters are specified after the method name, inside the parentheses. You can add as many parameters as you want, just separate them with a comma. Check out the example below:


```py
def add(a,b):
    res = a + b
    print (res)
    
add(2,2)
```

**Return statement**

In the previous chapters, whenever we performed calls to methods, they were always returning some kind of value, right? However, in the examples we've seen up until now, we are not returning anything from our methods, are we?
So, this clearly tells us that the return statement is not mandatory. In any case, most of the methods are meant to return some kind of value. Let's review again the add() method example, using a return statement this time:


```py
def add(a,b):
    res = a + b
    return res
    
r = add(3,4)
print (r)
```

<br>
<br>

## Exercise 9
Inside the `robot_control` folder, create a new Python script named `test_methods.py`
- Create a new method that gets 3 integer numbers (between 0 and 359) as parameters.
- The method will then call the `get_laser()` method using the integer numbers as parameters, in order to get the corresponding laser reading for each one.
- Finally, it will return a list containing the 3 different laser readings. Outside the method, you will print these 3 values.

Please try to do it by yourself unless you get stuck or need some inspiration. You will learn much more if you fight for each exercise.

### Solution
<details>
<summary>test_methods.py</summary>

```py
from robot_control_class import RobotControl

robotcontrol = RobotControl()

def get_laser_values(a,b,c):
    r1 = robotcontrol.get_laser(a)
    r2 = robotcontrol.get_laser(b)
    r3 = robotcontrol.get_laser(c)

    return [r1, r2, r3]

l = get_laser_values(0, 150, 300)

print ("Reading 1: ", l[0])
print ("Reading 2: ", l[1])
print ("Reading 3: ", l[2])
```
</details>

Execute in a terminal:

```sh
cd ~/work_experience_ws/src/work_experience
cd robot_control
python test_methods.py
```

<br>
<br>


## Let's play some more with the robot!

For the following exercises, we are going to introduce two new methods found in `robot_control_class.py`:

- `move_straight_time (motion, speed, time)`: As the name itself says, this method will allow you to move the robot in a straight line. You will need to pass three parameters to it.
    - _motion_: Specify here if you want your robot to move forward ("forward") or backward ("backward").
    - _speed_: Specify here the speed at which you want your robot to move (in m/s).
    - _time_: Specify here how long you want your robot to keep moving (in seconds).

- `turn (clockwise, speed, time)`: As the name itself says, this method will allow you to turn the robot. You will need to pass three parameters to it.
    - _clockwise_: Specify here whether you want your robot to turn clockwise ("clockwise") or counter-clockwise ("counter-clockwise").
    - _speed_: Specify here the speed (angular speed) at which you want your robot to turn (in rad/s).
    - _time_: Specify here how long you want your robot to keep turning (in seconds).

Both methods will _return a string_, indicating the motion they have performed.

**IMPORTANT NOTE**: Remember, in order to be able to use the methods to control the robot, you will need to do two things:

1. Import the Python class contained in the `robot_control_class.py` file. You can do this with the following line (place it at the top of your program).

    ```py
    from robot_control_class import RobotControl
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

## Exercise 10

- Inside the `robot_control` folder, add a new Python script named `test_methods2.py`
- Inside this new file, do the necessary calls to methods in order to:
    - Move the robot forward for 5 seconds at 0.3 m/s
    - Turn the robot clockwise for 7 seconds at 0.3 rad/s

Please try to do it by yourself unless you get stuck or need some inspiration. You will learn much more if you fight for each exercise.

### Solution
<details>
<summary>test_methods2.py</summary>

```py
from robot_control_class import RobotControl

robotcontrol = RobotControl(robot_name="summit")

robotcontrol.move_straight_time("forward", 0.3, 5)
robotcontrol.turn("clockwise", 0.3, 7)
```
</details>

By now, you probably know how to execute this file, but in case you need a refresh, do not hesitate to go back to previous sections.

<p align="center">
    <img src="https://github.com/ori-systems/work_experience/blob/main/assets/section_1/test_methods2.gif">
</p>

<br>
<br>

## Exercise 11

1. Close Gazebo simulator:
Ctrl + c in the terminal when Gazebo is running

2. Launch a new simulation:
In a terminal:
    ```sh
    roslaunch turtlebot3_gazebo turtlebot3_stage_4.launch
    ```

3. Drive manually the robot to point A (see image below)
    In order to teleoperate the robot with the keyboard, launch the teleoperation node with below command in a new terminal:
    ```sh
    roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch
    ```

4. Inside the `robot_control` folder, create a new Python script that, using the same methods introduced in the previous exercise, _helps the robot to go from point A to point B_.

<p align="center">
    <img src="https://github.com/ori-systems/work_experience/blob/main/assets/section_1/turtlebot_ex_11.png" width=45% height=45%>
</p>