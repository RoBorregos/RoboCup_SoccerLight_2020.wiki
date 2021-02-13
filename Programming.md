## Overview
Algorithm and control of the robot.
## Tech used
Arduino, C++, Pixy2, HiTechnic IR Seeker V2, time of flight, gyroscope, multiplexer.
## Control
Free movement of the robot at any given angle with three omni-directional wheels.
This is achieved through working with the motors as vectors in space.
### Motors
```c++
  float m1 = cos(degToRad(150-dir));
  float m2 = cos(degToRad(30-dir));
  float m3 = cos(degToRad(270-dir));
  int speedA = int(m1*power);
  int speedB = int(m2*power);
  int speedC = int(m3*power);
```

## Logic Algorithm
Logic allows the robot to track the ball and score while staying in the field.
### Seeker
```c++
  switch(InfraredBall.Direction){
    case 1: 
      Advance in direction 180°
      break;
    case 2: 
      Advance in direction -150°
      break;
    ...
```

## Installation Requirements
Arduino MEGA & Nano
## Additional modifications and improvements
Increase testing to ensure coordination of sensors.
Implement test to check if sensors are congruent with each other.
Add automatic calibration for sensors.
## References/Support links
[Using the IR Sensor](https://robosoccerbot.wordpress.com/3-add-sensors/using-the-ir-sensor/)

[Controlling omni-directional Wheels](https://www.researchgate.net/publication/228680998_Controlling_omni-directional_Wheels_of_a_MSL_RoboCup_autonomous_mobile_robot)