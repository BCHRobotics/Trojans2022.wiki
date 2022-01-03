# Subsystems

Subsystems are where we declare methods directly related to the system itself, as well as the base methods for autonomous. Drive is one of the most complicated subsystems that we have, as it is the most complicated when it comes to autonomous routes.

## Subsystem Abstract Class

Each new subsystem that gets created must `extend` the Subsystem class, this will force the individual subsystems to inherit the methods from the base class. These methods that get inherited from the base class are very important as they define the structure of the subsystem.

The 3 methods that get inherited are:

`firstCycle()`: 
This is the first method that will be called during the runtime of the subsystem.
For example, you can add code like setting PID contestants for the subsystem.

`calculate()`:
This is the method that will run constantly while the robot is enabled, here you can set the speed of the motors from the variables defined in the class.
For example, in drive, the motor outputs for the drivetrain are sent to the motor controllers.

`disable()`:
This method is called when the robot is disabled, all the motors should be set to turn off.

## Autonomous in the subsystem

In the subsystem, you declare the control loops of the autonomous. For example, in the drive we have the method `DriveToPoint()` here is the code that takes in all the inputs for where the robot needs to drive, and applies the PID calculation from the sensors, and applies them to the drivetrain.