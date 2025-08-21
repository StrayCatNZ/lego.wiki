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

#aux_motor = Motor(Port.C)

gp = XboxController()

drive = 0
steer = 0

duty_cycle = 0.5

while True:

    drive = -gp.joystick_left()[1] * duty_cycle
    steer = gp.joystick_left()[0] * duty_cycle

    left_motor.dc(drive - steer)
    right_motor.dc(drive + steer)

    #aux_motor.dc(gp.joystick_right()[0])

```

## Balancer

```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import Motor, ColorSensor
from pybricks.iodevices import XboxController
from pybricks.parameters import Port, Direction, Color
from pybricks.tools import wait, StopWatch
from pybricks.geometry import Axis

# Initialize motors.
left = Motor(Port.C, Direction.COUNTERCLOCKWISE)
right = Motor(Port.D)
left.reset_angle(0)
right.reset_angle(0)

xb = XboxController()

# Initialize hub
hub = TechnicHub()

steering = 0
reference = 0

# Initialize position buffer for speed calculation.
DT = 5
window = int(300 / DT)
buf = [0] * window
idx = 0
angle = 0
DRIVE_SPEED = 300
PAUSE = 5000


while abs(angle) < 40:
    # Get angular rate and estimated angle.
    rate = hub.imu.angular_velocity(Axis.Y)
    angle += rate * DT / 1000

    # Get motor position.
    position = (left.angle() + right.angle()) / 2

    # Calculate motor speed.
    speed = (position - buf[idx]) / (window * DT) * 1000
    buf[idx] = position
    idx = (idx + 1) % window

    reference += xb.joystick_left()[1] / 100 * DRIVE_SPEED * DT / 1000 * 2

    # Calculate duty cycle.
    diff = position - reference
    duty = 0.018 * rate + 19 * angle + 0.45 * diff + 0.16 * speed

    # Account for battery level and type.
    duty *= 7200 / hub.battery.voltage()

    # Calculate steering.
    steering = xb.joystick_left()[0] / 5

    # Apply duty cycle for balancing and steering.
    left.dc(duty + steering)
    right.dc(duty - steering)

    # Wait some time.
    wait(DT)

left.dc(0)
right.dc(0)
hub.light.on(Color.RED)

wait(5000)

hub.system.shutdown()
```

## Color Sensor

```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import Motor, ColorSensor
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch

hub = TechnicHub()

motor1 = Motor(Port.A)

cs = ColorSensor(Port.D)

while True:
    if cs.color == Color.YELLOW:
        motor1.dc(50)
    elif cs.color == Color.RED:
        motor1.dc(-50)
    else:
        motor1.dc(0)
```

## Distance Sensor

```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import Motor, UltrasonicSensor
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch

hub = TechnicHub()

motor1 = Motor(Port.A)

ds = UltrasonicSensor(Port.D)

while True:
    motor1.dc(ds.distance)

```