A trajectory is a set of segments that are run in order to get from point A to B to C and so on. The lower `dt` for your trajectory, the more segments you generate per second for your trajectory. Increasing the number of segments per second for your trajectory results in smoother motion, but it means you must run code to process the segment more frequently.

Some teams process their trajectories at `50Hz` by having it run in their Command's periodic, as we used to do. Some teams use wpilib's `Notifier` class, to run their `Runnable` at their `dt`. We've had trouble using `Notifier`, so we are creating our own thread that runs our `Runnable`, at `100Hz`, meaning out `dt` is `0.01`.

Trajectories require waypoints in order to generate segments. You can enter numbers like most teams using Jaci's Pathfinder do, or you can use a visual tool. `frc254` had a tool to generate waypoints to import into their TrajectoryLib, and `frc862` forked and updated `frc254`'s cheesy-path, and named it `light-path`. They also ported TrajectoryLib to generate the segments in the tool itself. We went ahead and forked `frc862`'s `light-path` into [our `waypoint-gen` repository](https://github.com/frc5687/waypoint-gen). From now on we will refer to our fork as `outlier-path`. 

We generate a path with `outlier-path`. We tend to use `26` for the Wheelbase Width (actually called track). For the `max velocity`, it is recommended to use less than `80%` of your actual max speed, which we calculated as `150in/s`. This is because we obey the max velocity for the path, but in order to turn we have to provide different speeds to the sides of our tank drive drivetrain. We usually stick to `100in/s^2` for our max acceleration and have been using `200` for our max jerk, but we should look into this as the `poofs` have it as `660` by default.

When we generate a path, we create a class that inherits `DynamicPathCommand`. This class loads the path from an overridden method in the child class. When `DynamicPathCommand` initializes, it creates the Thread to run `processSegment()` at `100Hz`. What happens in `processSegment()` is essentially:

1. Get traveled distance for the left and right sides of the `DriveTrain`.
2. Get our velocity in inches for second for the left and right sides.
3. Feed each `TrajectoryFollower.calculate()` (one per side) its respective distance traveled and the velocity in inches per second for that side. In return, we get the desired velocity for that side, which we will call `speedLeftMotor` or `speedRightMotor`. Each `TrajectoryFollower` knows its half of the trajectory (segments for the left or right side), so it returns the feed forward (what we pre-generated with `outlier-path`) velocity plus any adjustments to the velocity that must be made in order to keep up with our desired position with the help of a PID loop.
4. 

Run a `P` loop with our `observedHeading`, which we get with `DriveTrain.getCheesyYaw()`, which ranges from `-180` to `180`. If the robot is heading to the left, it will have a positive value, and if the robot is veering to the right, it will have a negative value. `DriveTrain.getCheesyYaw()` essentially returns `DriveTrain.getYaw()` * `-1`, because the IMU regards veering to the right as positive and veering to the left as negative.

We then get our `goalHeading` from the current segment. Then we calculate our `angleDiff` with `goalHeading - observedHeading`. If our goal is to be at `-30deg` and we are currently at `-20deg`, then our `angleDiff` will be `-10deg`.

Our `kP` for our `P` loop is referred to as `kT`, or `kTurn`. `frc254` is known for using `0.8`, as most teams run with that, but some adjustments may have to be made. Our `P` loop is just the `angleDiff` * `kT`, so if we were to use a `kT` of `0.8`, and our `angleDiff` was `-10deg`, then our `P` loop would return `-8`.
