It is possible to add to the existing any sort of camera as long as its manufacturer developed a ROS Sdk, for the system to interact with it. In case it didn't a ROS interface will have to be build to that camera.

### Adding another RealSense ZR300 + Upboard unit

1. Configure the Upboard IP to be static (check the other Upboads `/etc/network/interfaces` file) and reboot. Confirm with `ifconfig` that it was correctly set up.
2. Deactivate crontab by commenting everythin in the file show by the command `crontab -e`
3. Copy the server key to acess without password  `ssh-copy-id sipg@UPOARD_IP`
4. Run `setupupb.sh UPBOARD_IP` where UPBOARD_IP is the IP you configured in the previous step
    - This will install ROS, the realsense ROS SDK, tmux and it will clone this repo onto the Upboard.
5. Find the camera unique identifier (Serial ID), to do this:
   1. Start ros with `roscore` on the server
   2. Do `roslaunch realsense_camera zr300_nodelet_rgbd.launch` in the upboard connected to the new camera.
   3. Look for the Serial Number, in the console:  ![Rvidere](https://github.com/DonHaul/Rvidere/blob/master/media/serialid.png)
6. Create a launch file in `catkin_ws/src/launch` names `CAMERA_NAME.launch`
It should be like so
```
<launch>
  <include file="$(find realsense_camera)/launch/zr300_nodelet_rgbd.launch">
	<arg name="camera" value="CAMERA_NAME" />
	<arg name="serial_no" value="SERIAL_NUMBER" />
  </include>
</launch>
```

7. Finally go to the instance of this repo in that UpBoard and add the ip, name, and camera name to the already existing list in `sysconfig.txt`, do the same in the repo instance on the server

8. Also, add the server ip to the Upboards `/etc/hosts` file:
`10.0.26.172 metro_server01`


### Adding another Camera Model on an already existing Upboard or server on this ROS network

1. Install the ROS sdk for that Camera on the computer it will be plugged into

2. Find the camera id, look in the (ROS sdk for that camera how to obtain it)

3. Create a launch file as specified above.

4. To launch that camera, you have to run that launchfile, after you have started the whole system.
