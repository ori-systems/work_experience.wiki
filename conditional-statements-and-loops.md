# Conditional Statements

In programming, decisions are made using conditional statements, mostly in the form of if statements. In most cases, the decision will depend on the value of variables or arithmetic expressions. These expressions are evaluated to the boolean values True or False, in the following way:

If the conditional statement is True, one action will be taken.
If it's False, another action will be taken.

Let's analyse the following situation:

If there is a wall in front of the robot closer than 1 metre, I will stop the robot so that it doesn't crash. Otherwise, I will keep moving my robot forward! In any case, I will print the reading of the laser.

Let's convert this thought into a flowchart, to try to understand it better:

<p align="center">
    <img src="https://github.com/ori-systems/work_experience/blob/main/assets/section_1/if.png" width=50% height=50%>
</p>

The above flowchart may result in a Python script like this:

```py
if wall_is_close:
    stop_robot() 
    
else:
    keep_moving()
    
print_reading()
```

As you can see, the if statement is used in order to decide which block of code is executed. If the first condition is True, then the 1st block (`stop_robot( )`) will be executed. If it's False, then the 2nd block will be executed (`keep_moving( )`). In both cases, the `print_reading( )` method will be executed.

The simplest form of an if statement in Python looks like this:
```py
if condition_1:
    # Indented statements
    statement
    statement
elif condition_2:
    # Indented statements
    statement
.
.
.

else:
    # Indented statements
    statement
    statement
```

As you may have already noticed, the statements that are inside the condition are indented. These indented blocks of code are executed only if the "condition" is evaluated as True.

Summarising, the general form of the if statement in Python looks like this:
```py
if condition_1:
    statement_block_1
elif condition_2:
    statement_block_2

.
.
.

elif another_condition:    
    another_statement_block
else:
    else_block
```

- If the condition `condition_1` is True, the statements of the block `statement_block_1` will be executed.
- If not, `condition_2` will be evaluated. If `condition_2` evaluates to True, `statement_block_2` will be executed.
- If `condition_2` is False, the other conditions of the following elif conditions will be checked
- Finally, if none of them has been evaluated to True, the indented block below the else keyword will be executed.

<br>
<br>

## Exercise 6
Two new methods are introduced:

- `move_straight()`: As its name says, this method will allow you to start moving the robot in a straight line.
- `stop_robot()`: As its name says, this method will allow you to stop the robot from moving.

<br>

Now,
- Inside the `robot_control` folder, create a new Python script named `test_if.py`.
- Inside the script, create a program that reproduces the flowchart shown above.

In the simulation, you should see how your robot starts moving because the distance to the wall is higher than 1 metre, until it crashes against the wall.


Please try to do it by yourself unless you get stuck or need some inspiration. You will learn much more if you fight for each exercise.

### Solution
<details>
<summary>test_if.py</summary>

```py
from robot_control_class import RobotControl

robotcontrol = RobotControl()

a = robotcontrol.get_laser(0)

if a < 1:
    robotcontrol.stop_robot()

else:
    robotcontrol.move_straight()

print ("The laser value received was: ", a)
```
</details>

Execute in a terminal:
```sh
cd ~/work_experience_ws/src/work_experience
cd robot_control
python test_if.py
```

<p align="center">
    <img src="https://github.com/ori-systems/work_experience/blob/main/assets/section_1/test_if.gif">
</p>

For the Section 1, you can reset the world, or, in other words, go back to the initial state, from `Edit -> Reset World` or by using the `Ctrl+R` shortcut. 

The program you created in the previous exercise is not very useful if we want the robot to avoid colliding with walls.
This is because in our program, the condition (is the wall closer than 1 metre?) is only evaluated one time, when we execute the program. At that point, the wall is further than 1 metre, so we tell our robot to start moving forward. But... what happens after? As the robot starts moving forward, the wall keeps getting closer and closer. Unfortunately, we are not evaluating the condition anymore, so we can't detect that the wall has gotten closer.

So... how could we keep evaluating this condition in our program in order to be able to detect the updated distance to the wall? Well, let me introduce you to the **Loops**!

<br>
<br>

# Loops
In many cases, when creating more complex programs, it will be necessary to evaluate a sequence of statements repeatedly. For instance, check out the following flowchart:

<p align="center">
    <img src="https://github.com/ori-systems/work_experience/blob/main/assets/section_1/while.png" width=50% height=50%>
</p>

The above flowchart may result in a Python script like this:

```py
while wall_is_not_closer_than_1meter:
    keep_moving()
    
stop_robot()
```

In the flowchart above, the condition is checked repeatedly. In this case, the condition we are checking is if there is a wall less than 1 metre in front of the robot. If not, we will have to keep moving the robot until the condition is matched. Only when the laser detects the wall at less than 1 metre (the condition is True) will we be able to go outside the loop.

Python provides two different types of loops: 
- while loop 
- for loop

To gain a deeper understanding of the different types of loops in Python, please follow the link provided below. 
- https://wiki.python.org/moin/ForLoop
- https://wiki.python.org/moin/WhileLoop

<br>
<br>

## Exercise 7
- Inside the `robot_control` folder, create a new Python script named `test_while.py`
- Inside the script, create a program that reproduces the flowchart shown [above](https://github.com/ori-systems/work_experience/wiki/conditional-statements-and-loops/_edit#loops).

In the simulation, you should see how your robot starts moving because the distance to the wall is higher than 1 metre, initially. Then, it keeps moving until the wall is closer than 1 metre, which is when it will stop.

Please try to do it by yourself unless you get stuck or need some inspiration. You will learn much more if you fight for each exercise.

### Solution
<details>
<summary>test_while.py</summary>

```py

from robot_control_class import RobotControl

robotcontrol = RobotControl()

a = robotcontrol.get_laser(0)

while a > 1:
    robotcontrol.move_straight()
    a = robotcontrol.get_laser(0)
    print ("Current distance to wall: %f" % a)

robotcontrol.stop_robot()

print ("Wall is at %f metres! Stop the robot!" % a)
```
</details>

<p align="center">
    <img src="https://github.com/ori-systems/work_experience/blob/main/assets/section_1/test_while.gif">
</p>

<br>
<br>

## Exercise 8

- Inside the `robot_control` folder, create a new Python script named `test_for.py`
- Call the `get_laser_full()` method in order to get the full list of laser readings.
- Create a for loop that iterates over all the values of the list, and calculates the higher value of them all.
- Print this value to the user.

Please try to do it by yourself unless you get stuck or need some inspiration. You will learn much more if you fight for each exercise.

### Solution
<details>
<summary>test_for.py</summary>

```py
from robot_control_class import RobotControl

robotcontrol = RobotControl()

l = robotcontrol.get_laser_full()

maxim = 0

for value in l:
    if value > maxim:
        maxim = value

print ("The higher value in the list is: ", maxim)
```


