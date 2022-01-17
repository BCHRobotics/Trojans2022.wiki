# Robot

This is the folder that contains the base part of the robot, this is what WPILIB and the field will call throughout the operation of the code.

## Main

This is the first entry point of the robot code, this is the first class that gets called when the robot starts.
In the contructor, it calls the `RobotBase.startRobot(Robot::new);`, this starts the robot code.
We will **NOT** modify this class, as it can break the whole code.

## Robot

This is the class that has multiple methods that get called by WPILIB and the field to handle what the robot should be doing.

`autonomusInit()`:
This method gets called **once** when autonomous is enabled.

`autonomusPeriodic()`:
This method gets called **periodically** while autonomous is enabled.

`teleopInit()`:
This method gets called **once** when teleop is enabled.

`teleopPeriodic()`:
This method gets called **periodically** while teleop is enabled.

`diasabledInit()`:
This method gets called **once** when the robot is disabled.

`disabledPeriodic()`:
This method gets called **periodically** while the robot is disabled.

`testInit()`:
This method gets called **once** when test is enabled.

`testPeriodic()`:
This method gets called **periodically** while test is enabled.

## Constants

In this class we set variables that are constant and never change during the operation of the robot, this includes:
* Controller dead zones
* Wheel diameter
* PID
* etc.