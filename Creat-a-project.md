Install ROS:
```
http://wiki.ros.org/noetic/Installation/Ubuntu
```

Make a directory for your workspace. First make a `src` folder then make the workspace with catkin:
```
mkdir src
catkin_make -DPYTHON_EXECUTABLE=/usr/bin/python3
```
Source your workspace:
```
echo "source /ros1_ws/devel/setup.bash" >> ~/.bashrc
```
Go to `src`. Every new package you want to make should be there. Then make a package, following by the dependencies you will need.
```
cd src/
catkin_create_pkg my_package std_msgs rospy roscpp
```