The following page will list the full installation instructions. 

## Prerequisites
The following is a list of the software needed to install and run the code.   
1. Laptop - Kubuntu  Trusty (14.04)  
2. Raspberry PI 2 - Ubuntu 14.04 LTS for ARM  
4. ROS - Jade Turtle  
6. Rosserial  
7. Rosserial - Version 0.7.1  
8. Rosserial_Python - Version 0.7.1  
9. Rosserial_Arduino - Version 0.7.1  
10. ROS OpenCV - Version 3.1  
11. ROS BridgeCV - Version 1.11.12  

The following software is not required but was used in the installation and deployment of the code. 
1. SSH Server
2. Vim
3. Arduino IDE

## Installing

### Operating System
The following section describes the requirements of the Raspberry Pi 2 OS as well as the connected Laptop.  Note: All the following steps must be completed for both installations.  

#### Laptop
ROS is intended to work on linux based operating systems.   
Note: Check the current installation page. This project was created in ROS Jade. On the installation page it says it only supports :
> “Trusty (14.04), Utopic (14.10) and Vivid (15.04)”

This project was created and tested on Kubuntu  Trusty (14.04).  
Link to download: http://cdimage.ubuntu.com/kubuntu/releases/14.04/release/  
Installation Guide: https://help.ubuntu.com/community/Installation  

#### Raspberry Pi
For the Raspberry PI Ubuntu Trusty for ARM was installed.   
Note: Check the current installation page. This project was created in ROS Jade. On the installation page, it says it only supports :  
> “Trusty (14.04), Utopic (14.10) and Vivid (15.04)”

This project was created and tested on Ubuntu 14.04 LTS for ARM.  
Link to image download and installation guide: https://wiki.ubuntu.com/ARM/RaspberryPi  

### Installing SSH (For the Raspberry PI 2)
``` bash
sudo apt-get install openssh-server
``` 

### Ros Jade
ROS Installation Guide: http://wiki.ros.org/jade/Installation/Ubuntu.   
``` bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'  
sudo apt-key adv --keyserver hkp://pool.sks-keyservers.net:80 --recv-key 0xB01FA116  
sudo apt-get update  
sudo apt-get install ros-jade-desktop-full  
sudo rosdep init  
rosdep update  
sudo apt-get install python-rosinstall  
```
### Ros Serial
Ros Wiki Page: http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup  
Rosserial GitHub Page: https://github.com/ros-drivers/rosserial  
The software was built and tested on the following versions:
 - Rosserial - Version 0.7.1 (2015-07-06)
 - Rosserial_Python - Version 0.7.1  (2015-07-06)
 - Rosserial_Arduino - Version 0.7.1 (2015-07-06)

sudo apt-get install ros-jade-rosserial
sudo apt-get install ros-jade-rosserial-arduino
``` bash
cd ~/MercerSubProject
catkin_make
catkin_make install
```
### Install Ros OpenCV
The software was built and tested on the following versions:
 - Version 3.1

To install OpenCV use the following guide.  
http://docs.opencv.org/3.0-last-rst/doc/tutorials/introduction/linux_install/linux_install.html

### Install Ros Bridge_CV
The software was built and tested on the following versions:  
 - Version 1.11.12

From: http://wiki.ros.org/cv_bridge
``` bash
python <vison_opencv dir>/cv_bridge/setup.py build
python <vison_opencv dir>/image_geometry/setup.py build
```

### Updating Ros Packages
To update all the ros packages:  
Open a console  
Run the following commands:  
``` bash
sudo apt-get update
sudo apt-get dist-upgrade
```
If asked type “Y” to complete the installation