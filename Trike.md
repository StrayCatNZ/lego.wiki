```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import Motor
from pybricks.iodevices import XboxController
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch

hub = TechnicHub()

hub.light.on(Color.RED)

drive_motor = Motor(Port.A)
steer_motor = Motor(Port.B)

gp = XboxController()

drive = 0
steer = 0

while True:

    drive = gp.joystick_left()[1] - gp.triggers()[0] + gp.triggers()[1]
    steer = -gp.joystick_left()[0] * 0.40

    drive_motor.dc(drive)
    steer_motor.track_target(steer)
```