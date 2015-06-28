This is an atempt to use the ROS Jade ubuntu packages and python bindings to setup a ROS node in PolyVR and access information from another node via network.

### ROS packages under [Ubuntu](http://wiki.ros.org/jade/Installation/Ubuntu) 

    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
    sudo apt-key adv --keyserver hkp://pool.sks-keyservers.net --recv-key 0xB01FA116
    sudo apt-get update
    sudo apt-get install ros-jade-ros-base ros-jade-rospy
    sudo rosdep init
    rosdep update
    echo "source /opt/ros/jade/setup.bash" >> ~/.bashrc
    source ~/.bashrc

### Python service and client [tutorial](http://wiki.ros.org/ROS/Tutorials/WritingServiceClient%28python%29)
    