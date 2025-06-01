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

hub.light.on(Color.GREEN)

left_motor = Motor(Port.A)
right_motor = Motor(Port.B, Direction.COUNTERCLOCKWISE)

r = Remote()

drive = 0
steer = 0

while True:

    if Button.LEFT_PLUS in r.buttons.pressed():
        drive = 30
    elif Button.LEFT_MINUS in r.buttons.pressed():
        drive = -30
    else:
        drive = 0

    if Button.RIGHT_PLUS in r.buttons.pressed():
        steer = 30
    elif Button.RIGHT_MINUS in r.buttons.pressed():
        steer = -30
    else:
        steer = 0

    left_motor.dc(drive - steer)
    right_motor.dc(drive + steer)
```