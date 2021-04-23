# Goal
There are a couple of core areas of Ramsete that I would like to document/explain that I believe are important to successfully use Ramsete.

# Important Content
Understanding these topics will be very helpful in using Ramsete.  This is content that can't be found by putting Ramsete into a robot project but by reading WPILib docs, reading the code behind RamseteCommand and other files, and a few other sources.

1. Geometry Of Ramsete
2. Planned Path vs Actual Path
3. frc-characterization

## Geometry Of Ramsete
The first thing is to understand what a Pose is. 

The robot can be 2 meters in the x-direction and 3 meters in the y-direction from a defined origin at the corner of the field. But that doesn't define the orientation or heading of the robot.

A pose is a location on the field and a rotation at that given point.

The Ramsete system defines a robot's location by defining where the center of the robot is. This is important because the robot rotates on the spot around the center of the robot. 

## Planned Path vs Actual Path
So a path can be defined by setting a start pose and an end pose.










