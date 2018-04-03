1) After installing ROS successfully on ubuntu run following commands to check if the environment variables are set.
$ printenv | grep ROS

2) To set up the .sh files
$ source /opt/ros/kinetic/setup.bash

3) Now creating and building catkin_workspace:
$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws/
$ catkin_make

4) Sourcing the new setup .sh* file
$ source devel/setup.bash

5) To make sure your workspace is properly overlayed by the setup script, make sure ROS_PACKAGE_PATH environment variable includes the directory you're in. 
$ echo $ROS_PACKAGE_PATH

o/p should be----> $/home/youruser/catkin_ws/src:/opt/ros/kinetic/share
 