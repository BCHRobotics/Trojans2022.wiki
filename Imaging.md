# Imaging

Imaging is the folder for vision tracking methods, in this one we are using the limelight.

## Limelight

Limelight class is the main class that we will call to get information about the limelight and the targets it sees.

`Limelight()`: 
Creates the instance of limelight from the Network Tables.

`setLimelightState() and getLimelightState()`: 
Gets and sets the limelight target type that we are looking at.

`getTargetInfo()`:
Gets info related to the target we are looking at. See `LimelightTarget`.

`setLedMode()`:
Changes the mode of the LEDs on the limelight. 1-off, 2-blink, 3-on

`getTargetX()`:
Gets the x position of the target on the camera.

`getTargetY()`:
Gets the y position of the target on the camera.

`getTargetExists()`:
True if the target can be seen on the camera, false otherwise.

`getTargetArea()`:
Get the pixel area of the target on the camera.

`getVisionTargetDistance()`:
With some math, and knowing the size of the target, it will calculate the distance from the target.

## LimelightTarget

Stores information about a captured target from the limelight.

Getters:
`getX()`
`getY()`
`getDesiredTargetType()`
`isTargetFound()`

Setters:
`setX()`
`setY()`
`setDesiredTargetType()`
`setTargetFound()`
