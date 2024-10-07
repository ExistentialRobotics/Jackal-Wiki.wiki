Welcome to the Jackal-Wiki!

This is a guide being built for new users of the Jackal wanting a better understanding of how to use the robot. We will also include information about doing remote development for robotics in general and some tips for using ssh, x11, etc. 

## SSH
guides to use ssh can be found in the pamplet from Clearpath, but we will include a quick summary here.
Steps:
1. Ensure you and the robot are on the same network. Usually this is Wavlink5G or a local ethernet connection.
2. use `ssh administrator@192.168.<router-specific-number>.<device-specific-number>` Where `router-specific-number` (`10` for Wavlink5G, `131` for ethernet) is shared by both devices, either from the router or from a static ip you set on your ethernet connection. As an example, if your local ethernet address is `192.168.50.10` you will not be able to ssh to the jackal because the `router-specific-number` is different. `device-specific-number` is like a device id, which should be labeled on the jackal, if you are using ethernet, it is always `1`. For example, connecting over ethernet would be `ssh administrator@192.168.131.1` 
3. use `ssh -X ...` to allow for x11 forwarding 

## Connecting Jackal to Mobile Hotspot:
1. SSH into Jackal either through wired conenction or through network.
2. `cd`
3. `ls /etc/netplan` to show existing network configurations that the Jackal will attempt to connect to on boot. By default, Jackal attempts connection in the order of highest to lowest.
4. `cp /etc/netplan/99-erl- /etc/netplan/<some-filename>`
5. Reboot Jackal.

## TFs
To create a pdf for the TF tree of the robot:

`rosrun tf2_tools view_frames.py`

## Jackal ROS Service
* To restart `ros.service`: `sudo systemctl restart ros.service`
   * `ros.service` runs on boot and calls `/usr/sbin/ros-start` which is auto-generated
* To stop `ros.service`: `sudo systemctl stop ros.service`
   * `ros.service` stops with `/usr/sbin/ros-stop`
* To view status of `ros.service`: `systemctl list-units --type=service --all | grep ros`
   * Check for 'active' and 'running'
* ROS launch files launched on startup are in `/etc/ros/noetic/ros.d`
* Take care in making edits to `/home/administrator/catkin_ws` since it runs on startup.

## Guide To Jackal ROS Startup and Configuration
On startup the systemd service `ros.service` with a unit file at `/lib/systemd/system/ros.service` runs automatically that calls the `/usr/sbin/ros-start` script and on shutdown of `ros.service` calls `/usr/sbin/ros-stop`. The `ros-start` script will call all launch files in `/etc/ros/noetic/ros.d` with no arguments (default values are important here). This is called from the systemd program, and uses an environment specified in the `/lib/systemd/system/ros.service` file. We have modified this file to include `/etc/environment` so we can set a `ROBOT_NAMESPACE` environment vairalbe that is visable system wide. Other variables can be set here, but take care as they are applied to all users on the system, including root, so don't include things like `PYTHON_PATH`, these belong in your `.bashrc` file of the user.  

## Changes:
Jackal1:
* N/A

Jackal2:
* Added alias to cd  to `/etc/ros/noetic/ros.d` called `ros_startup`
* Created new `/etc/ros/noetic/ros.d` folder to remove unnecessary launch files.
* added `ROBOT_NAMESPACE=jackal2` to `/etc/environment/`
* Edit to ros.service in `/lib/systemd/system/ros.service` add `EnvironmentFile=/etc/environment` so that it will read the `ROBOT_NAMESPACE` environment variable 
* Changed tf prefixes to include /jackal2 in:
   * `~/dcist/SFSAM/realsense.sh` - Does this need to have a call to the env var?
   * `/etc/ros/noetic/ros.d/ouster.launch`
   * `/home/administrator/catkin_ws/src/jackal/jackal_description/launch/description.launch`
   * `~/jackal_robot/src/jackal_public/jackal_viz/rviz/robot.rviz` - change TF Prefix and Fixed Frame on local machine
   * `/etc/ros/noetic/ros.d/um7.launch`
   * `~/catkin_ws/src/jackal/jackal_control/config/robot_localization.yaml`
   * `~/catkin_ws/src/jackal/jackal_control/launch/teleop.launch` - for interactive_marker_twist_server
* Removed ekf_localization from starting on boot by setting default arg to 0

##
### 