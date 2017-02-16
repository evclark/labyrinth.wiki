#Setup your sources.list
Setup your computer to accept software from packages.ros.org. ROS Kinetic ONLY supports Wily (Ubuntu 15.10), Xenial (Ubuntu 16.04) and Jessie (Debian 8) for debian packages.
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```

#Set up your keys
```
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
```

#Installation
First, make sure your Debian package index is up-to-date:
```sudo apt-get update```

Now install ROS-Base: (Bare Bones) ROS package, build, and communication libraries. No GUI tools.
```sudo apt-get install ros-kinetic-ros-base```

#Initialize rosdep
Before you can use ROS, you will need to initialize rosdep. rosdep enables you to easily install system dependencies for source you want to compile and is required to run some core components in ROS.
```
sudo rosdep init
rosdep update
```

#Automatically load the ROS environment in each new shell
ROS needs the proper ROS environment to be loaded in each shell you want to run it on. In our case, we only have 1 environment (basic Kinetic), so we'll just add it to every shell.

Use your favorite editor to add the following line to the end of your ~/.bashrc: ```source /opt/ros/kinetic/setup.bash```