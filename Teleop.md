# Teleop

In this section of the robot code, we will take the input from the drivers and sensors and output them to the robot. This code gets called when the robot is enabled and in mode `teleop` which is the 2 mins and 15 secs of the match that is after the 15-sec autonomous period.

## TeleopComponent

This is an `abstract` class that creates the following methods when `extended`:

`firstCycle()`:
This code will be called when teleop is first initalized.

`calculate()`:
This code will be called periodically when teleop is enabled.

`disable()`:
This code will be called when teleop is disabled.

## TeleopControl

This class runs each of the teleop classes: `TeleopDriver` and `TeleopOperator`. It runs each of the teleop's methods of runCylcle, disable, and firstCycle.

The constructor for this class initializes the other teleop classes.

## TeleopDriver and TeleopOperator

In these two classes, we create the calls to make the robot react to the drivers input.
In the `TeleopDriver` class we call everything related to the robot drive, for example, taking the drivers inputs and outputting them to the drivetrain.
In the `TeleopOperator` class, we call everything related to the operation of other systems then drive, this could be shooter, hanging, intake, etc.

In addition to the TeleopDriver and TeleopOperator class, we can make more classes for more controllers or other modes.