This is the wiki entry for how to install and use Pathfinder for an FRC Java Project. This guide covers both Toast and WPILib installation, however the actual code and examples are the same for both.  

# Downloading Pathfinder
Go to the [releases page](https://github.com/JacisNonsense/Pathfinder/releases) and download the latest Pathfinder Java release (get the `.jar` file)

# Including Pathfinder in your Project
## WPILib
Copy the Pathfinder-Java jar file to `<user home>/wpilib/user/lib`. In your project, open the `build.properties` file and uncomment the line `#userLibs=${user.home}/wpilib/user/lib` (remove the `#` from the front to uncomment). 

**NOTE:** on Windows, `<user.home>` will be `C:\Users\<your name>`. On Linux, it will be `/home/<your user>`. On Mac, it will be `/Users/<your user>`.

## Toast
Create a folder in your project called `libs/` and copy the Pathfinder Jar there. GradleRIO will automatically pick up the dependency and load it.

# Using the Library
Whenever you want to generate a trajectory, you can do so using the `Pathfinder` class.
```java
Waypoint[] points = new Waypoint[] {
    new Waypoint(-4, -1, Pathfinder.d2r(-45)),      // Waypoint @ x=-4, y=-1, exit angle=-45 degrees
    new Waypoint(-2, -2, 0),                        // Waypoint @ x=-2, y=-2, exit angle=0 radians
    new Waypoint(0, 0, 0)                           // Waypoint @ x=0, y=0,   exit angle=0 radians
};

Trajectory.Config config = new Trajectory.Config(Trajectory.FitMethod.HERMITE_CUBIC, Trajectory.Config.SAMPLES_HIGH, 0.05, 1.7, 2.0, 60.0);
Trajectory trajectory = Pathfinder.generate(points, config);
```
You can also modify the trajectory for either Swerve or Tank drive
```java
TankModifier modifier = new TankModifier(trajectory).modify(0.5);
// OR
SwerveModifier modifier = new SwerveModifier(trajectory).modify(0.5, 0.5, SwerveModifier.Mode.SWERVE_DEFAULT);
```

More about this can be seen in the Pathfinder-Java README.
```