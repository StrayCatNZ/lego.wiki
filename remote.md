Driving a robot base with a lego remote

![image](https://github.com/user-attachments/assets/b4d87acc-80b0-48d8-8668-b5edd2ab1bd0)

[Building Instructions](/StrayCatNZ/lego/blob/main/bot1.pdf)

```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import Motor, Remote
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch

hub = TechnicHub()

left_motor = Motor(Port.A)
right_motor = Motor(Port.B, Direction.COUNTERCLOCKWISE)

r = Remote()

while True:
    if Button.LEFT_PLUS in r.buttons.pressed():
        left_motor.dc(30)
        right_motor.dc(30)
    elif Button.LEFT_MINUS in r.buttons.pressed():
        left_motor.dc(-30)
        right_motor.dc(-30)
    elif Button.RIGHT_PLUS in r.buttons.pressed():
        left_motor.dc(30)
        right_motor.dc(-30)
    elif Button.RIGHT_MINUS in r.buttons.pressed():
        left_motor.dc(-30)
        right_motor.dc(30)
    else:
        left_motor.dc(0)
        right_motor.dc(0)
```