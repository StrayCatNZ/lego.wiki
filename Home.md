Welcome to the lego wiki!

Here is some code to get you started with pybricks :)

`from pybricks.hubs import TechnicHub`
`from pybricks.pupdevices import Motor, Remote`
`from pybricks.parameters import Button, Color, Direction, Port, Side, Stop`
`from pybricks.robotics import DriveBase`
`from pybricks.tools import wait, StopWatch`

`hub = TechnicHub()`

`hub.light.on(Color.RED)`

`left_motor = Motor(Port.A)`

`while True:`
    `left_motor.dc(40)`