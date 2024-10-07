
## 10/7/2024
Jackal1:

* added `ROBOT_NAMESPACE=jackal2` to `/etc/environment/`
* Edit to ros.service in `/lib/systemd/system/ros.service` add `EnvironmentFile=/etc/environment` so that it will read the `ROBOT_NAMESPACE` 
* added `jackal_description` to `/home/administrator/catkin_ws/src` to set the namespace of the tf_tree
* added startup launch files to `/etc/ros/noetic/ros.d` for the realsense camera and realsense static tf.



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