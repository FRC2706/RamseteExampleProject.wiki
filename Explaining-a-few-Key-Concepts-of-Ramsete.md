# Go to WPILib docs tutorial on implementing Ramsete
https://docs.wpilib.org/en/stable/docs/software/examples-tutorials/trajectory-tutorial/index.html

The tutorial on the WPILib docs does a very good job of explaining how to implement Ramsete. I can not explain it as well as they can.
The page I'm writing here should explain a few additional concepts about Ramsete that will greatly help with troubleshooting any problems or improving the accuracy.

# Difference between the tutorial and Merge's implementation
Merge uses the other constructor of RamseteCommand that strips out the code to go from desired velocity to desired voltage. The command will instead pass left and right velocities to the drivetrain. 

Then in the drivetrain tankDriveVelocites method (which is named setVelocities in this repo) is has the same functionaily as the normal constructor of RamseteCommandMerge. The difference is instead of adding the output of SimpleMotorFeedforward and the P loop, it lets the talon calculate the P loop and passes the SimpleMotorFeedforward through the DemandType.ArbitraryFeedForward. (The talon adds ArbFF to the output it calculates for PIDF, except in this case I, D and F are 0 so it's only added to P.)

The other difference is the RamseteController is extended in RamsteControllerLogging to log the pose from odometry, desired pose, error between odometry and desired, desired velocity and desired acceleration. RamseteControllerLogging jumps right before the calculate method is called to store the values passed into it.

## frc-characterization and what the 3 values mean
The frc-characterization tool logs the voltage required to make the robot go at a certain velocity (measured with encoders). It takes this data and calculates 3 constants.

SimpleMotorFeedforward is a class that will use these 3 constants to figure out what voltage a motor needs to run at to achieve a desired velocity and acceleration. 

ksVolts is the volts required to overcome static friction and get the chassis rolling. This constant is multiplied by a -1 if the desired velocity is negative.

kvVoltSecondsPerMeter is the number of volts required for every meter per second of velocity. This constant is multiplied by the desired velocity.

kaVoltSecondsSquaredPerMeter is the number of volts required for every meter per second squared of acceleration. This constant is multiplied by the desired acceleration.

These are then added together and the motor is instructed to go that many volts.

This equation works well can have a bit of error since it doesn't have any information about if the robot is actually going the right velocity. For this reason it needs a P loop to support it. This P loop just looks at the difference between the desired velocity and measured velocity, multiples that error by a gain and adds it on top of the SimpleMotorFeedforward calculation. That means this 4th constant will added a certain number of volts for every meter per second of error. However Merge has moved the P loop to run on the talon instead of the RoboRio so the units are slightly different.

## Flow of Ramsete

The image below shows all the different pieces of Ramsete and how they flow into each other.

![](https://user-images.githubusercontent.com/43829793/115941394-30b08080-a473-11eb-9db8-ce784be0de7e.PNG)

















