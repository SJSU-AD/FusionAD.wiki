# About
This guide details hardware and software setup instructions for the [Swiftnav Piksi Multi GNSS Module](https://www.swiftnav.com/piksi-multi)

# Base Station GPS
## Prerequisite
Make sure you install the Swiftnav console software on base station laptop. The software corresponding to your laptop's operating system can be found [here](https://www.swiftnav.com/resource-library?product=Swift%20Console&category=installer&release=latest&filters=no&title=Swift%20Console). Wiring diagrams as well as in depth instructions regarding GPS antenna and base station setup can be found [here](https://support.swiftnav.com/customer/en/portal/articles/2771177).


## Steps
- Set up the antenna tripod and connect the antenna cable to the GPS
- Plug in the base station to the base station laptop, and the 12V power to the base station (There should be a small pigtail with the plug attached to one of the 12V batteries in the blue cart)
- Run the console software  
  - It should have a small prompt for which USB port to connect to the GPS (usually there's just one option), baud rate, and flow control  
- Set the USB port, baud rate set to 115200, flow control = None, and click OK  
- The main screen will pop up, and start showing the satellite signals
- Wait for around 2 minutes for the base station and hotspot to gather enough satellite data
- Navigate to the settings tab
- Under the survey position section, click on the broadcast option
- Click on the AUTO SURVEY on the right side of the window, you should see the surveyed position change upon the auto survey action
- Click save to device
- Check the command log at the bottom of the windows, make sure no error to saving to device

- Once all those checks out, you can close the console, and unplug your laptop
- Leave the base station running  as is, don't touch the tripod antenna.

# Ego GPS
- Make sure the GPS is plugged in through the Serial-USB cable  
- Check with `sudo chmod 666 /dev/USB0` to validate that the USB port is opened and has admin privileges  
- Launch the master startup launch file (`roslaunch control master_control.launch`) [when ready](https://github.com/SJSU-AD/FusionAD/wiki/Testing-Procedures). This launch file will launch the required drivers to run the SwiftNav GPS.  
