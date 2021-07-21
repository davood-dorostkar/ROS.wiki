### Rationale
You need to have a package created in the ROS workspace. Inside package's `src` place your `.cpp` files. <br>

Every time you make changes to your files, you have to re-make with `catkin_make` in the workspace folder. <br>

Two file types can be run in ROS: **python files** and **binary files**. C++ files are being compiled to binary before execution. 
***
### Configuration For C++ only
In `CMakeLists.txt`:
```
add_executable(<package> src/file.cpp)
```
***
### Structure
The overall structure of a node is like:
```
#include "ros/ros.h"
#include "geometry_msgs/Twist.h"
#include "turtlesim/Pose.h"
#include <sstream>
using namespace std;
ros::Publisher velocityCommand;
ros::Subscriber poseSensor;
turtlesim::Pose currentPosition;
const double PI = 3.14159265359;

double now();
void updatePose(const turtlesim::Pose::ConstPtr &pose_msg);
void plan();

int main(int argc, char **argv)
{
    ros::init(argc, argv, "planner");
    ros::NodeHandle node;
    velocityCommand = node.advertise<geometry_msgs::Twist>("/turtle1/cmd_vel", 1000);
    poseSensor = node.subscribe("/turtle1/pose", 10, updatePose);
    ros::Rate loop(0.5);
    plan();
    ros::spin();
    return 0;
}
```
***

### Publisher & Subscriber
Here we have a node called `planner`. The two first lines initialize the node. The next lines introduce the node as a publisher and subscriber respectively. The `advertise` line does not publish anything (just defines) until you publish the publisher object (here `velocityCommand`). Here it publishes to the `/turtle1/cmd_vel` topic which has a message of types `geometry_msgs::Twist`. You can then publish it like:
```
velocityCommand.publish(velocity_msg);

```

However, the subscriber line is enough as soon as you define the callback function (here `updatePose`). Here it is subscribing to the `/turtle1/pose` topic that has a message of type `turtlesim::Pose::ConstPtr`.
***

### Execution speed
The `ros::Rate` object handles the frequency at which data transfer is being done. You can then execute it like:
```
ros::Rate loop(100);
.
.
.
loop.sleep();
```

The `ros::spin()` function waits until you kill the process with `Ctrl+C`. If using `ros::spinOnce()` it is executed only once.
***

### Time
To get time in seconds: 
```
ros::Time::now().toSec()
```
***

### Data manipulation
You can create messages and access their member data like:
```
geometry_msgs::Twist velocity_msg;
velocity_msg.linear.x = speed;
```