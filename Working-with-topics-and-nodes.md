Fist of all run master node:
```
roscore
```
You can run a node with:
```
rosrun <package name> <node name with file extension>
ex: rosrun my_package talker.py
```
Get a list of running topics(messages):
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
