# I/O methods
Input/ Output (or I/O) methods:
- Print
- Input

To gain a deeper understanding of I/O methods in Python, please follow the link provided below. By exploring the linked resource, you can explore the various I/O methods in Python and enhance your knowledge in this fundamental aspect of the language.
https://realpython.com/python-input-output/

<br>

## Exercise 5
Inside the `~/work_experience_ws/src/robot_control` folder, create a new Python script named `test_input.py`.

Inside the script, create a code that does the following:
- First, it asks the user to enter a number between _0_ and _359_.
- Second, it calls the `get_laser()` method, using the entered number as the parameter.
- Finally, it prints the response of the `get_laser()` method to the user.

Please try to do it by yourself unless you get stuck or need some inspiration. You will learn much more if you fight for each exercise.

### Solution
<details>
<summary>test_input.py</summary>

```py
from robot_control_class import RobotControl

num = int(input("Select a number between 0 and 359: "))

rc = RobotControl()
a = rc.get_laser(num)

print ("The laser value received is: ", a)
```
</details>

Execute in a terminal:

```sh
cd ~/work_experience_ws/src/work_experience
cd robot_control
python test_input.py
```
