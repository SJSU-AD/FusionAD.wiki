# FusionAD Frames
## GPS and Lidar Frame
The `control` module utilizes a front-axle tracking control law used in Stanford University's 2007 entry to the DARPA Grand Challenge, [Stanley](https://github.com/SJSU-AD/FusionAD/files/2717576/hoffmann_stanley_control07.pdf). Therefore, it is necessary for the localization and master_transforms modules to transform from the each sensor's own coordinate frame to the front-axle frame defined as `odom`. 

The GPS frame from the `geodesy` module is declared as `gps` and the Lidar frame from the `loam_velodyne` utility is show declared as `/camera_init`. The homogeneous transforms are applied using the [tf](http://wiki.ros.org/tf) library. 

The [robot_localization](http://docs.ros.org/kinetic/api/robot_localization/html/) package has been utilized to perform state-estimation.

## IMU Frame
Because the `razor_9_dof` driver does not adhere to [REP-105](http://www.ros.org/reps/rep-0105.html), there a rotation has been applied. Originally, the driver outputs `yaw = 0` when the IMU is pointing towards Magnetic North. However, the modules within this repo require `yaw = 0` when the IMU is pointing East. 

The pitch angle has also been multiplied by `-1` to adhere to REP-105.

## Figure of tf Tree
![localization_coordinate_frames](https://user-images.githubusercontent.com/29212589/50552116-4dd93980-0c41-11e9-98c6-773da9b15000.png)
