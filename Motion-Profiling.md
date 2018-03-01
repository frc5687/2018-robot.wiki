A trajectory is a set of segments that are run in order to get from point A to B to C and so on. The lower `dt` for your trajectory, the more segments you generate per second for your trajectory. Increasing the number of segments per second for your trajectory results in smoother motion, but it means you must run code to process the segment more frequently.

Some teams process their trajectories at `50Hz` by having it run in their Command's periodic, as we used to do. Some teams use wpilib's `Notifier` class, to run their `Runnable` at their `dt`. We've had trouble using `Notifier`, so we are creating our own thread that runs our `Runnable`, at `100Hz`, meaning out `dt` is `0.01`.

`frc862` forked and updated `frc254`'s cheesy-path, and named it `light-path`.

We generate a path with https://github.com/frc5687/waypoint-gen/tree/master/light-path. We tent to use `26` for the Wheelbase Width (actually called track) and use `0.01` for the `dt`, which is time between segments.