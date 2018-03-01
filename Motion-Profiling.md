# Abstract

A trajectory is a set of segments that are run in order to get from point A to B to C and so on. The lower `dt` for your trajectory, the more segments you generate per second for your trajectory. Increasing the number of segments per second for your trajectory results in smoother motion, but it means you must run code to process the segment more frequently.

Some teams process their trajectories at `50Hz` by having it run in their Command's periodic, as we used to do. Some teams use wpilib's `Notifier` class, to run their `Runnable` at their `dt`. We've had trouble using `Notifier`, so we are creating our own thread that runs our `Runnable`, at `100Hz`, meaning our `dt` is `0.01`.

Trajectories require waypoints in order to generate segments. You can enter numbers like most teams using Jaci's Pathfinder do, or you can use a visual tool. `frc254` had a tool to generate waypoints to import into their TrajectoryLib, and `frc862` forked and updated `frc254`'s cheesy-path, and named it `light-path`. They also ported TrajectoryLib to generate the segments in the tool itself. We went ahead and forked `frc862`'s `light-path` into [our `waypoint-gen` repository](https://github.com/frc5687/waypoint-gen). From now on we will refer to our fork as `outlier-path`. 

We generate a path with `outlier-path`. We tend to use `26` for the Wheelbase Width (actually called track). For the `max velocity`, it is recommended to use less than `80%` of your actual max speed, which we calculated as `150in/s`. This is because we obey the max velocity for the path, but in order to turn we have to provide different speeds to the sides of our tank drive drivetrain. We usually stick to `100in/s^2` for our max acceleration and have been using `200` for our max jerk, but we should look into this as the `poofs` have it as `660` by default.

When we generate a path, we create a class that inherits `DynamicPathCommand`. This class loads the path from an overridden method in the child class. When `DynamicPathCommand` initializes, it creates the Thread to run `processSegment()` at `100Hz`. What happens in `processSegment()` is essentially:

1. Get traveled distance for the left and right sides of the `DriveTrain`.
2. Get our velocity in inches per second for the left and right sides.
3. Feed each `TrajectoryFollower.calculate()` (one per side) its respective distance traveled and the velocity in inches per second for that side. In return, we get the desired velocity for that side, which we will call `speedLeftMotor` or `speedRightMotor`. Each `TrajectoryFollower` knows its half of the trajectory (segments for the left or right side), so it returns the feed forward (what we pre-generated with `outlier-path`) velocity plus any adjustments to the velocity that must be made in order to keep up with our desired position with the help of a PID loop.
4. Run a `P` loop with our `observedHeading`, which we get with `DriveTrain.getCheesyYaw()`, which ranges from `-180` to `180`. If the robot is heading to the left, it will have a positive value, and if the robot is veering to the right, it will have a negative value. `DriveTrain.getCheesyYaw()` essentially returns `DriveTrain.getYaw()` * `-1`, because the IMU regards veering to the right as positive and veering to the left as negative.

We then get our `goalHeading` from the current segment. Then we calculate our `angleDiff` with `ChezyMath.getDifferenceInAngleDegrees(observedHeading, goalHeading)`. What is returned is "The change in angle from the first argument necessary to line up with the second. Always between -180 and 180". It is essentially `goalHeading - observedHeading`. If our goal is to be at `-30deg` and we are currently at `-20deg`, then our `angleDiff` will be `-10deg`. It is correct in that we need to turn a further `-10deg` in order to reach our `goalHeading`, if we are starting from our `observedHeading`.

Our `kP` for our `P` loop is referred to as `kT`, or `kTurn`. `frc254` is known for using `0.8`, as most teams run with that, but some adjustments may have to be made. Our `P` loop is just the `angleDiff` * `kT`, so if we were to use a `kT` of `0.8`, and our `angleDiff` was `-10deg`, then our `P` loop would return `-8`. What our `P` loop returns is referred to as our `turn`. Our `turn` will be added to the left speed and subtracted from the right speed. This means that if our `angleDiff` is `-10deg`, then we need to turn to the left, which means our turn should be positive so we increase our left speed and decrease our right speed. So we multiply `turn` by `-1` before returning it from `calculateTurn()`.

5. We add `turn` to `speedLeftMotor` and subtract `turn` from `speedRightMotor`. If our `turn` is `8` because we need to turn `10deg` to the right, then increasing our left speed and decreasing our right speed by turn will accomplish that.

6. We now have our `speedLeftMotorWithTurn` and `speedRightMotorWithTurn`. These are in inches per second. We now feed these to our talons in velocity mode (with the use of `Helpers.ips2talon()`). The talons accept velocity in pulses per 100 milliseconds. First, we divide our IPS by `10` to get inches per 100 ms (`ip100ms`). We divide `ip100ms` by the circumference of the wheel (`18.84`) to get rotations per 100ms, and then we multiply that by the number of pulses per rotation (`4096`), to finally get pulses per 100 milliseconds. The talons have their own `IDF` loop running at `1KHz`.

# Assumptions

## Encoders
We assume that the encoders are giving us proper values. Do the following when in doubt:

- Ensure both encoders are green
- Push the robot `n` inches by hand, and verify in the SmartDashboard that we detected `n` inches of movement. If you pushed the robot in a straight line, then the left and right reading should be the same.

## Gyro
We assume that the Yaw given by the IMU is positive when the robot turns to the right, and negative when the robot turns to the left. This is why we have `getCheesyYaw()` in `DriveTrain` that returns the negative of `getYaw`(). When in doubt, do the following:

- Turn the robot 90 degrees clockwise. Is the yaw `90`? Is the cheesy yaw `-90`?
- Turn the robot 45 degrees counterclockwise (from start). Is the yaw `-45`? Is the cheesy yaw `45`?