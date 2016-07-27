##Overview
Before running your code on the robot, you must make sure that all the port values in `RobotMap` match up with the actual wiring of components.

##RoboRIO Configuration

The RoboRIO has an online configuration tool that allows you to view all the motor ports. While connected to the roboRIO, go to [http://roboRIO-9999-FRC.local](http://roboRIO-9999-FRC.local)
[[https://github.com/CMUFeiyue/Guides/blob/master/images/ports/onlineconfig00.PNG]]

Once there, you can click on the "Talon SRX" icons on the left
[[https://github.com/CMUFeiyue/Guides/blob/master/images/ports/onlineconfig01.PNG]]

## Joysticks
If your code uses a joystick (like the [Programming your Robot](Programming-the-Robot) code), connect it to your computer. Open the driver station and go to the USB tab to make sure your joystick is connected. Make sure that the port also matches the value of the joystick port in ```RobotMap.java```. In the case shown the port of the joystick should be 0.

```java
public static final int JOYSTICK_PORT = 0;
```

[[https://github.com/CMUFeiyue/Guides/blob/master/images/ports/joystickports00.PNG]]