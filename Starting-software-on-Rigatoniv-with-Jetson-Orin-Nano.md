# Starting software on Rigatoniv with Jetson Orin Nano

These are the steps to launch ROS2 code on Rigatoniv.

## Mount Jetson
Currently we are only using tape–mount for Jetson is being 3d printed. For now, duct tape. In the near future, use mounting rail to connect Jetson to Rigatoniv. Also must plug in the power cable, ethernet cable from the microcontroller, and usb-a to the Intel Realsense 435 Camera.
> Jetson power may need to be turned on. Check the two green buttons on Rigatoniv for the one that says "Jetson Power"

## Connect to Jetson
Currently only wired ssh works for the Jetson. Connect computer with usb-c to Jetson. Open the terminal/shell, and enter the following command.
```
ssh roboracing@192.168.55.1
```
> The current IP address of the Jetson is 192.168.55.1. If the ssh stalls, the IP address may be different and may need to be changed

If this works, your terminal should now change and say ```roboracing```, along with more information.

## Start ROS2 Nodes
Once the ssh works, run the following command to navigate to the proper project.
```
cd Desktop/roboracing-rigatoniv-base
```
Make sure to source both ROS2 packages and any local packages with the following two commands.
```
source /opt/ros/humble/setup.bash
source ./install/setup.bash
```
If you have made any changes to your code that you want to be reflected, make sure to build with ```colcon build```.
> Make sure to pull changes from github before because the Jetson may not be connected to wifi when you ssh into it

Once this is done, launch the code. This may depend on what code you are running, but the following will launch all relevant nodes.
```ros2 launch launch_robot test.launch.py```