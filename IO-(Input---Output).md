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

Output is used to send the commands to the motors.

### IRobotOutput

Each class in the output must `implement` the interface `IRobotOutput`.

Methods defined in the interface `IRobotOutput`:

`stopAll()`:
This method will be called when we want to stop all the outputs, i.e. disabling the robot.

### RobotOutput

This is the class that will initiate all the other output classes.

In this class, you will define all the output classes for each subsystem. For example in the base code, we are initiating the `DriveOutput`, when you make a new output class you will add a call to the contractor in this class.

### Output Subclasses

In each of the output subclasses, you will define all the outputs (i.e. Motor(s), Relay(s), LED(s), etc.)

For example in `DriveOutput` we create the Motors:
```java
    private CANSparkMax driveL1;
    private CANSparkMax driveL2;
    private CANSparkMax driveR1;
    private CANSparkMax driveR2;
```

Then in the constructor which will be protected (protected meaning that only classes in this folder can call it) we will call initiate the outputs.

For example in `DriveOutput` we initiate the motors:
```java 
    this.driveL1 = new CANSparkMax(11, MotorType.kBrushless);   
    this.driveL2 = new CANSparkMax(12, MotorType.kBrushless);   
    this.driveR1 = new CANSparkMax(15, MotorType.kBrushless);
    this.driveR2 = new CANSparkMax(16, MotorType.kBrushless); 

    this.driveL1.setInverted(true);
    this.driveR1.setInverted(false);

    this.driveL2.follow(this.driveL1, false);
    this.driveR2.follow(this.driveR1, false);

    this.driveL1.setSmartCurrentLimit(60, 10);
    this.driveL2.setSmartCurrentLimit(60, 10);
    this.driveR1.setSmartCurrentLimit(60, 10);
    this.driveR2.setSmartCurrentLimit(60, 10);
```

Then we create all the setters for each of the outputs.

For example in `DriveOutput` we have setters for the two drive sides:

```java
    public void setDriveLeft(double speed) {
        this.driveL1.set(speed);
    }

    public void setDriveRight(double speed) {
        this.driveR1.set(speed);
    }
```

This can also get more complicated, as the SparkMax encoders are built into the motors themselves we need a way for the sensor classes to get access to them.

In `DriveOutput` we create getters for the encoders:

```java
    public CANEncoder getDriveL1Encoder() {
        return this.driveL1.getEncoder();
    }

    public CANEncoder getDriveL2Encoder() {
        return this.driveL2.getEncoder();
    }

    public CANEncoder getDriveR1Encoder() {
        return this.driveR1.getEncoder();
    }

    public CANEncoder getDriveR2Encoder() {
        return this.driveR2.getEncoder();
    }
```

## Dashboard

This is the class that is used to interface with the Dashboard (This one will be input and output)

Methods included in this class:

`updateAll()`: This is used to call all the update methods in the `Dashboard`. 
For example, we call `updateSensorDisplay()` which will push all the data from the sensors that we put in the method.

`getPIDConstants()`: This will get the PID constants that have been set in the dashboard and update them for the subsystems.

`putPIDConstants()`: This will put the current PID constants defined onto the dashboard.

## DriverInput

In this class, we define all the driver inputs (controllers)

At the top we define the controllers we will be using:
```java
    private Controller driver;
    private Controller operator;
```

Then in the constructor, we set the port that the controllers will be assigned to:
```java
    private DriverInput() {
        this.driver = new Controller(0);
        this.operator = new Controller(1);
    }
```

After that we create the getters for the controller, this will be used in the teleop classes to receive the inputs on the controllers:
```java
    public Controller getDriverController() {
        return this.driver;
    }

    public Controller getOperatorController() {
        return this.operator;
    }
```

Then at the end, we have some extra methods for buttons that will be used to set the auto. Some of the methods we have there include:
- getAutoOverride()
- getResumeAutoButton()
- getAutonStepIncrease()
- and more, please read code to see them all.

