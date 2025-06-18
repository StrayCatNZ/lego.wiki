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