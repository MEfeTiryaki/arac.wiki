# Yükleme

## Ubuntu

## ROS Kinetics

## Gazebo 

## Catkin tools
Catkin tools eğitselleri ve yükleme [kılavuzu](https://catkin-tools.readthedocs.io/en/latest/installing.html)
```sh
 sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
 wget http://packages.ros.org/ros.key -O - | sudo apt-key add 
```
Then
```sh
* sudo apt-get update
* sudo apt-get install python-catkin-tools
```

## Github 
### Git nasıl kullanılır
```sh
 mkdir ~/git
 cd ~/git
 git clone "repo_link_here"
 cd ~
 mkdir catkin_ws
 mkdir catkin_ws/src
 
 ln -sn ~/git/arac ./
 
 cd ~/catkin_ws

 source /opt/ros/kinetic/setup.bash
 catkin init
 catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
 catkin build arac"
```

### SSH ile belge çekme

