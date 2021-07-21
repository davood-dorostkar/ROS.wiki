### Simple Structure
```
#!/usr/bin/env python

import rospy

def talker():
    rate = rospy.Rate(2)
    i = 1
    while not rospy.is_shutdown():
        loginfo("davood")
        pubObject.publish(")
        i = i + 1
        rate.sleep()


if __name__ == "__main__":
    try:
        rospy.init_node("talker_node")
        pubObject = rospy.Publisher("talker_topic", depth, queue_size=10)
        talker()
    except:
        pass
```