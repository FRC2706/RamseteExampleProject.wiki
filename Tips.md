I highly commented the Config file in this repo to explain what each constant of Ramsete is and how it affects the path.

If you are very confined in space and don't want to hit walls but trying a path for the first? Put the max acceleration to 0.5 m/s/s. This will make the robot drive very controllable and give you plenty of time to hit disable. 

If you hit disable while it has a high velocity, I've seen the robot travel 5 meters from inertia alone. Turning on brake mode will stop this from happening.

Trajectories can start and end with velocities! You can tell a trajectory to end at a specific velocity and switch into another piece of auto code without having to go down to a velocity of 0.

There are some TrajectoryConstraints that can force the robot to reduce its speed in given areas. May be useful if you plan to use sensors in a given area. Slowing down a specific area also gives the robot more time to compensate for any error.

If you have 2 ramsete paths going from driving forwards to driving backwards, it will plan a path that decelerates to 0 m/s. That means it will ask for voltages below 5 volts. But we want to apply a much higher voltage to make it switch directions faster. To get around this, tell the first trajectory to end with some velocity (either max velocity or slightly lower) and tell the second trajectory to start with a velocity of 0. This way the RamseteController will see some error when the second path starts and ask for more than 5 volts to be applied to compensate.

Ramsete does **not** have accumulative error. If you have multiple ramsete paths running in a row, as long as wheels don't slip and gyro hasn't drifted too much, when you ask the robot to be at a specific point away from the origin, that is **not** relative to where the last path ended up.

_Copied from comments in this repo's setVelocity method in DriveBase.java_ -> ArbFF accepts a value from -1 to 1. This is a percentage output to apply. It considers 100% (or a value of 1) to be the voltage coming into the TalonSRX. So to give the motor the voltage calculated from SimpleMotorFeedforward, SimpleMotorFeedforward's value is divided by the bus voltage, then the talon multiplies it by the bus voltage. Because it is done this way, it means VoltageCompensation should NOT be on since it will conflict.

Acceleration is **SUPER IMPORTANT** to deal with when the mechanism has a lot of inertia. A robot drivetrain has over 120 lbs of inertia!

I was getting massive problems where the talon was flickering between the value ramsete was giving it and going an output of 0 (solid orange means output of 0 and green/red means either forward or backward). It turned out motor safety is automatically enabled for a differentialDrive object (used for joystick controls). Motor safety has a timer that makes sure the motor is given a new value to go at every robot cycle. If it doesn't receive a value because the network is slow or other reasons, it doesn't want the robot to run into a wall and tells the motor to stop(). The stop() tells the motor controller to give a voltage of 0 volts until a new setpoint is given. So to fix this, whenever the DriveBase gives a setpoint to the talon, its crucial to inform motor safety of this setpoint by running the .feed() method in motor safety, which in this case is in the DifferentialDrive object.