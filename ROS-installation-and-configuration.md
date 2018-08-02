# Install ROS on raspberry pi

Follow [this](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi)

Make sure to specify `-j1` when running `make` or `catkin_make` because of memory issue.

# Install package from git

[This](https://answers.ros.org/question/240235/how-to-install-packages-from-github/)

**Important** : Make sure you don't have other programs running when running `catkin_make`, otherwise it will freeze even with `-j1`.

# Communicate with ROS master hosted on another machine

From raspberry pi, run
```
export ROS_MASTER_URI=http://<the host's ip, can be local>:11311/
export ROS_IP=<raspberry pi's ip>
```