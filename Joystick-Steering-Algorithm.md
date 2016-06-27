To map a joystick to a differential robot (e.g. one that can turn in one place), there must be a mapping to differentiate between normal driving and pivoting. In our software this is done as follows - imagine the joystick position on a circle to follow the instructions:

* below and above the y-axis there is a 20° pivoting zone that leads to turning the robot if the joystick is inside the zone
* forward and backward are mapped to 90°/270° on the circle, 0° lies to the right
* speed is controlled via the distance from the circle's center