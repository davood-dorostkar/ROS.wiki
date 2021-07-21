### Configuration
Add these configuratins besides general ones:
```
  <build_depend>message_generation</build_depend>
  <exec_depend>message_runtime</exec_depend>
```
```
find_package(catkin REQUIRED COMPONENTS
  message_generation
)

add_message_files(
  FILES
    depth.msg
)

generate_messages(
  DEPENDENCIES
)

catkin_package(
 CATKIN_DEPENDS roscpp rospy std_msgs message_runtime
)
```
