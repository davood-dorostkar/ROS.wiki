### Make the file executable
```
    #!/usr/bin/env python
```
***
### Main loop and Init node
```
if __name__ == "__main__":
    rospy.init_node("talker_node")
```
***
### Define Publisher & Subscriber
```
    pubObject = rospy.Publisher("topic", String, queue_size=10)
    pubObject.publish(<message>)
    subObject = rospy.Subscriber("topic", String, callBack)
```
***
### Execution speed
```
    rate = rospy.Rate(2)
.
.
.
    rate.sleep()
```
***
### Print on terminal
```
    rospy.loginfo("davood")
or
    print("davood")
```
***
### Handle `Ctrl+C`
```
    while not rospy.is_shutdown():
```
***
### Define Subscriber CallBack
```
def reaction(msg):
    rospy.loginfo("I got this: %s", msg)
```
***
### Wait for messages to arrive
```
rospy.spin()
```
***
### Simple Publisher
```
#!/usr/bin/env python

import rospy
from std_msgs.msg import String


def talker():
    pubObject = rospy.Publisher("talker_topic", String, queue_size=10)
    rate = rospy.Rate(2)
    while not rospy.is_shutdown():
        rospy.loginfo("davood")
        pubObject.publish("davood")
        rate.sleep()


if __name__ == "__main__":
    rospy.init_node("talker_node")
    talker()

```
***
### Simple Subscriber
```
#!/usr/bin/env python

import rospy
from std_msgs.msg import String


def reaction(msg):
    rospy.loginfo("I got this: %s", msg)


def listener():
    subObject = rospy.Subscriber("talker_topic", String, reaction)
    rospy.spin()


if __name__ == "__main__":
    rospy.init_node("listener_node")
    listener()

```
***
