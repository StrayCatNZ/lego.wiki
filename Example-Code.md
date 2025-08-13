## Color Light Matrix

### Turn it on
```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import ColorLightMatrix
from pybricks.parameters import Color, Port

hub = TechnicHub()

lm = ColorLightMatrix(Port.A)

lm.on(Color.RED)
```

### Animate color patterns
```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import Motor, ColorSensor, UltrasonicSensor, ForceSensor, ColorLightMatrix
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch

hub = TechnicHub()

sw = StopWatch()

lm = ColorLightMatrix(Port.A)

colors1 = [
    Color.RED, Color.RED, Color.RED, 
    Color.BLACK, Color.BLACK, Color.BLACK, 
    Color.BLUE, Color.BLUE, Color.BLUE,
    ]
colors2 = [
    Color.BLUE, Color.BLUE, Color.BLUE,
    Color.BLACK, Color.BLACK, Color.BLACK, 
    Color.RED, Color.RED, Color.RED, 
    ]

while True:
    if sw.time() < 100:
        lm.on(colors1)
    elif sw.time() < 200:
        lm.on(colors2)
    else:
        sw.reset()
```

### Rainbow spinny thing.
```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import Motor, ColorSensor, UltrasonicSensor, ForceSensor, ColorLightMatrix
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch

hub = TechnicHub()

sw = StopWatch()

lm = ColorLightMatrix(Port.A)

colors = [
    Color.RED, Color.ORANGE, Color.YELLOW, 
    Color.GREEN, Color.CYAN, Color.BLUE, 
    Color.VIOLET, Color.BLACK]

while True:
    if sw.time() > 50:
        sw.reset()
        colors.append(colors.pop(0))
        lm.on([colors[0], colors[1], colors[2], colors[7], Color.WHITE, colors[3], colors[6], colors[5], colors[4]])
```

## Ultrasonic Sensor

### Turn lights on.
```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import Motor, ColorSensor, UltrasonicSensor, ForceSensor
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch

hub = TechnicHub()

ds = UltrasonicSensor(Port.A)

ds.lights.on(100)
```

### Fade lights in and out.
```python
from pybricks.hubs import TechnicHub
from pybricks.pupdevices import Motor, ColorSensor, UltrasonicSensor, ForceSensor
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch

hub = TechnicHub()

sw = StopWatch()

ds = UltrasonicSensor(Port.A)

light = 0

dl = 2

while True:

    light += dl

    if light >= 100:
        dl = -2
    elif light <= -0:
        dl = 2

    ds.lights.on(light)
    #ds.lights.on([light, 100-light, light, 100-light])
```

## Prime Hub

### Light Matrix Icon
```python
from pybricks.hubs import PrimeHub
from pybricks.pupdevices import Motor, ColorSensor, UltrasonicSensor, ForceSensor
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop, Icon
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch

hub = PrimeHub()

while True:
    hub.display.icon(Icon.HAPPY)
```

### Gamepad Control
```python
from pybricks.hubs import PrimeHub
from pybricks.pupdevices import Motor
from pybricks.iodevices import XboxController
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop, Icon
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch, Matrix

hub = PrimeHub(broadcast_channel=66)

hub.light.on(Color.RED)

hub.speaker.beep(500, 200)

hub.display.text("OK");

hub.display.animate(
[
Matrix([
    [0,0,0,0,0],
    [0,0,1,0,0],
    [1,0,1,0,1],
    [0,0,1,0,0],
    [0,0,0,0,0]
]) * 100,
Matrix([
    [1,0,0,0,0],
    [0,0,0,1,0],
    [0,0,1,0,0],
    [0,1,0,0,0],
    [0,0,0,0,1]
]) * 100,
Matrix([
    [0,0,1,0,0],
    [0,0,0,0,0],
    [0,1,1,1,0],
    [0,0,0,0,0],
    [0,0,1,0,0]
]) * 100,
Matrix([
    [0,0,0,0,1],
    [0,1,0,0,0],
    [0,0,1,0,0],
    [0,0,0,1,0],
    [1,0,0,0,0]
]) * 100,
], 200)

left_motor = Motor(Port.A)
right_motor = Motor(Port.B, Direction.COUNTERCLOCKWISE)

gp = XboxController()

hub.speaker.beep(300, 200)

drive = 0
steer = 0

while True:

    drive = -gp.joystick_left()[1]
    steer = gp.joystick_left()[0]

    left_motor.dc(drive - steer)
    right_motor.dc(drive + steer)

    if Button.A in gp.buttons.pressed():
        hub.ble.broadcast([1, gp.joystick_right()[0], gp.joystick_right()[1]])
        hub.display.char("1")
    elif Button.B in gp.buttons.pressed():
        hub.ble.broadcast([2, gp.joystick_right()[0], gp.joystick_right()[1]])
        hub.display.char("2")
    elif Button.X in gp.buttons.pressed():
        hub.ble.broadcast([3, gp.joystick_right()[0], gp.joystick_right()[1]])
        hub.display.char("3")
    elif Button.Y in gp.buttons.pressed():
        hub.ble.broadcast([4, gp.joystick_right()[0], gp.joystick_right()[1]])
        hub.display.char("4")
    else:
        hub.ble.broadcast(None)
        hub.display.icon(Icon.HAPPY)
```

### Digger
```python
from pybricks.hubs import PrimeHub
from pybricks.iodevices import XboxController
from pybricks.pupdevices import Motor, ColorSensor, UltrasonicSensor, ForceSensor
from pybricks.parameters import Button, Color, Direction, Port, Side, Stop
from pybricks.robotics import DriveBase
from pybricks.tools import wait, StopWatch

hub = PrimeHub()

swing = Motor(Port.A, Direction.COUNTERCLOCKWISE)
boom = Motor(Port.B, Direction.COUNTERCLOCKWISE)
arm = Motor(Port.C, Direction.COUNTERCLOCKWISE)
bucket = Motor(Port.D, Direction.COUNTERCLOCKWISE)

gp = XboxController()

while True:
    swing.dc(gp.joystick_left()[0]*2)
    boom.dc(gp.joystick_left()[1]*2)
    arm.dc(gp.joystick_right()[1]*2)
    bucket.dc(gp.joystick_right()[0]*2)
```