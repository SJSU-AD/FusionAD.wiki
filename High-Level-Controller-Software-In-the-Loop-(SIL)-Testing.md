# Controls SIL
The controls software in the loop (C-SIL) modules is designed for providing a testing environment for high-level control packages in real-time.

## Source Code
The source directory of the C-SIL package is under ```FusionAD/src/utility/control_sil```.

## Control SIL functionality
* Steering Servo Model (Simple Quadratic Lag)
* Kinematic Bicycle Model

## Control SIL Inputs and Outputs
Input:
* ```/control/controlcmd``` 
    * Message Type: ```interface::ControlCmd```    

Output:
* ```/localization/state```
    * Message Type: ```interface::Chassis_state```

## Control SIL Parameters
* Simulation Time Steps
* Vehicle Wheelbase
* Vehicle initial positions and heading

## How to run the C-SIL package
```roslaunch control_sil control_sil_test.launch```
