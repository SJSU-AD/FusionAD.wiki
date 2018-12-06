# Pre-Test setup
## Red Car
- Validate whether [this checklist](https://github.com/SJSU-AD/FusionAD/wiki/Red-Car-Order-of-Operations) has been completed

## Black Car
No standard procedure available yet

# Path Following
## Setup
- [Set up GPS](https://github.com/SJSU-AD/FusionAD/wiki/GPS-Setup-Swiftnav-Piksi-Multi) (can be done in parallel with following setup instructions until launch files are launched)
- Retrieve a manually chosen path from [the GPS Visualizer website](http://www.gpsvisualizer.com/draw/) as a ".txt" file
- Follow the instructions found in the [Geodesy README](https://github.com/SJSU-AD/FusionAD/tree/develop/src/modules/geodesy#usage---onlinerosbag-validation) to specify the correct GPS path file in the [launch file](https://github.com/SJSU-AD/FusionAD/blob/develop/src/modules/geodesy/launch/geodesy.launch)
- Specify desired control gain in the [control.launch](https://github.com/SJSU-AD/FusionAD/blob/develop/src/modules/control/launch/control.launch) launch file 
- Launch everything with [this launch file](https://github.com/SJSU-AD/FusionAD/blob/develop/src/modules/control/launch/master_control.launch) using this command: 
```
roslaunch control master_control.launch
```
- Launch [the IMU launch file](https://github.com/SJSU-AD/FusionAD/tree/develop/src/modules/geodesy#usage---online-imu-validation) with this command to get yaw data:
```
roslaunch geodesy tf_launch.launch
```
- Turn on the switch on the car's dashboard. It should light up to indicate power is being supplied, and the wheels should turn to face forward, if they are not already there.

## Validation
- Echo the following topics to validate functionality:
  - GPS (`/gps/fix`)
  - IMU (`/imu`)
  - Yaw (`/geodesy/tf`)
  - ENU State (`/localization/state`) 

## Start Test
- Start recording [rosbag](http://wiki.ros.org/rosbag/Commandline) in desired directory with the following format:
```pathName_runNumber_gainValue_cmPerPointInterpolated```
**Example:** The command for straight line path, run 1 for that testing session, gain of 0, and 10 centimeters per point would look like this:
```
rosbag record -a -o straight_run1_gain0_10cmPerPnt
```
  - The output filename will be timestamped, so there is no need to worry about name conflicts.
  - Feel free to append information to the filename as necessary
- Turn on autonomous driving mode with the following command:
```
rostopic pub /control/mode std_msgs/Bool "data: true"
```
NOTE: Typing `rostopic pub /control/mode`, then pressing the `Tab` key twice will automatically bring up this command set default to publish "false" instead of "true"

## Stop Test
- The car should stop when it reaches the end of the path
- **If car is about to crash, stop it by turning off the main power switch on the dashboard.**
  - It's light should turn off to indicate that power is no longer being supplied
- Press `ctrl+c` on every running terminal window to stop all processes and stop recording bag data.

# Post Test Wrap up
- Shut down all nodes
- Turn off all power safely
- Clean up all equipment and place in proper storage locations
- Make sure all the batteries are plugged in and charged