# IO (Input / Output)

In this section of the robot code, we define everything related to the input (sensors) and output (motors) on the robot.

## Input

Input is used to get all the sensor data from the robot.

### ISensorInput

Each class in the input must `implement` the interface `ISensorInput`.

Methods defined in the interface `ISensorInput`:

`reset()`:
This method will be called to reset all the sensor positions. 
For example, the drive will set all the motor positions to 0, and the gyro heading to 0 degrees.

`update()`:
This method will be called continuously while the robot is on. This is used to get the sensor data from the robot and save them to variables


### SensorInput

This is the class that will initiate all the other input classes.

In this class, you will define all the input classes for each subsystem. For example, in the base code, we are initiating the `DriveInput`, when you make a new input class you will add a call to the constructor in this class.

### Input Subclasses

In each of the input subclasses, you will define all the inputs (i.e. Encoder(s), Gyro(s), Limit Switch(es), etc.)

For example in `DriveInput` we create the Encoders:
```java
    private CANEncoder driveL1Encoder;
    private CANEncoder driveL2Encoder;
    private CANEncoder driveR1Encoder;
    private CANEncoder driveR2Encoder;
```

Then in the constructor which will be `protected` (protected meaning that only classes in this folder can call it) we will call initiate the sensors.

For example in `DriveInput` we initiate the encoders:
```java
    this.driveL1Encoder = robotOutput.drive.getDriveL1Encoder();
    this.driveL2Encoder = robotOutput.drive.getDriveL2Encoder();
    this.driveR1Encoder = robotOutput.drive.getDriveR1Encoder();
    this.driveR2Encoder = robotOutput.drive.getDriveR2Encoder();

    // when factor 1 travels: 46.4
    double driveFactor = 100 / 46.4;
    this.driveL1Encoder.setPositionConversionFactor(driveFactor);
    this.driveL2Encoder.setPositionConversionFactor(driveFactor);
    this.driveR1Encoder.setPositionConversionFactor(driveFactor);
    this.driveR2Encoder.setPositionConversionFactor(driveFactor);
```

Then we create all the getters and setters for each of the sensors.

For example in `DriveInput` we have getters for the encoders:
```java
    public double getDriveL1Encoder() {
        return this.driveL1Encoder.getPosition();
    }

    public double getDriveL2Encoder() {
        return this.driveL2Encoder.getPosition();
    }

    public double getDriveR1Encoder() {
        return this.driveR1Encoder.getPosition();
    }

    public double getDriveR2Encoder() {
        return this.driveR2Encoder.getPosition();
    }
```

This can also become more complex as in the `DriveInput` class we also calculate the x, y, and theta position of the robot on the cartesian plane. Please review the class itself to understand how this works.

## Output

