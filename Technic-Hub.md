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