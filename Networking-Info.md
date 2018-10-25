# IP Addresses
Master = `10.1.1.50`  
TX2-Front = `10.1.1.60`  
TX2-Side = `10.1.1.61`  
Raspberry Pi-Front = `10.1.1.80`  
Raspberry Pi-Left = `10.1.1.81`  
Raspberry Pi-Right = `10.1.1.82`  

# How to Setup Ethernet Connections With ROS
Procedures regarding network setup with distributed nodes through ROS. In FusionAD, multiple Jetson TX2 and Raspberry Pi B+ devices require this setup process.

Make sure Ethernet cables are plugged in before setting up connections.

## Set Static IP Address
To use the GUI, enter `nm-connection-editor` on terminal, click on the relevant "Wired Connection" Ethernet option, and enter the settings with the "edit" button.

### Ubuntu 16.06 (Master Compute and TX2)
https://www.slothparadise.com/how-to-set-static-ip-on-ubuntu/

### Lubuntu (Raspberry Pi)


## Set Address Pointer in ROS
Add the following lines to the `~/.bashrc` file:  
```bash
export ROS_IP=10.1.1.50
export ROS_MASTER_URI=http://10.1.1.50:11311
```
Where ROS_IP is set to the IP address of the current device, and ROS_MASTER_URI is set to the IP address of the selected ROS Master device.

# How to Change Hostname
How to change a device's name, as seen on a network. This is useful when there are multiple devices of the same type on the same network