Fist of all run master node:
```
roscore
```
You can run a node with:
```
rosrun <package name> <node name with file extension>
ex: rosrun my_package talker.py
```
Get a list of running topics (A message is the **data** inside topic- A topic is the channel in which data is transferred):
```
rostopic list
```
Show a message value:
```
rostopic echo <topic>
```
Show a topic's type, publisher, subscriber:
```
rostopic info <topic>
```
Show a list of running nodes:
```
rosnode list
```
Show environment graph:
```
rqt_graph
```
If your nodes are written in C++ you need to add them in the `cmakelists` file inside **package folder**. Then run `catkin_make` again. Add node like this:
```
add_executable(talker_node src/talker.cpp)
target_link_libraries (talker_node ${catkin_LIBRARIES})
```
To see the messages being transferred in the project:
```
rosmsg list
```
To show the details of a certain message (Type of data):
```
rosmsg show <message name>
```
To publish message into topic:
```
rostopic pub <how many> <topic name> <message name> <data based on message type>
ex: rostopic pub -1 /turtle1/cmd_vel geometry_msgs/Twist '[3,1,0]' '[0,0,2]'
```
List of parameters (in contrast to variables) in the project:
```
rosparam list
```
Change parameters:
```
rosparam set <parameter name> <value>
```

