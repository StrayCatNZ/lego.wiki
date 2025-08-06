## Dumb Bot

```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import Motor
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.tools import wait
from urandom import randint

hub = TechnicHub()

hub.light.on(Color.GREEN)

left_motor = Motor(Port.A)
right_motor = Motor(Port.B, Direction.COUNTERCLOCKWISE)

while True:
    left_motor.dc(randint(-1, 1) * 100)
    right_motor.dc(randint(-1, 1) * 100)
    wait(randint(1000, 2000))


```

## Lego Remote

```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import Motor, Remote
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.tools import wait, StopWatch

hub = TechnicHub(observe_channels=[66])

hub.light.on(Color.GREEN)

left_motor = Motor(Port.A)
right_motor = Motor(Port.B, Direction.COUNTERCLOCKWISE)

#aux_motor = Motor(Port.C)

r = Remote()

drive = 0
steer = 0

while True:

    if Button.LEFT_PLUS in r.buttons.pressed():
        drive = 50
    elif Button.LEFT_MINUS in r.buttons.pressed():
        drive = -50
    else:
        drive = 0

    if Button.RIGHT_PLUS in r.buttons.pressed():
        steer = 50
    elif Button.RIGHT_MINUS in r.buttons.pressed():
        steer = -50
    else:
        steer = 0

#    if Button.RIGHT in r.buttons.pressed():
#        aux_motor.dc(50)
#    elif Button.LEFT in r.buttons.pressed():
#        aux_motor.dc(-50)
#    else:
#        aux_motor.dc(0)

    trans = hub.ble.observe(66)
    if trans and trans[0] == 1:
        steer = trans[1]
        drive = trans[2]

    left_motor.dc(drive - steer)
    right_motor.dc(drive + steer)
```

## Gamepad

```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import Motor
from pybricks.iodevices import XboxController
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch

hub = TechnicHub()

hub.light.on(Color.RED)

left_motor = Motor(Port.A)
right_motor = Motor(Port.B, Direction.COUNTERCLOCKWISE)

gp = XboxController()

drive = 0
steer = 0

while True:

    drive = -gp.joystick_left()[1]
    steer = gp.joystick_left()[0]

    left_motor.dc(drive - steer)
    right_motor.dc(drive + steer)
```