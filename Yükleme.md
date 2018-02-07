# Yükleme

## Ubuntu

## ROS Kinetics

## Gazebo 

## Catkin tools
Catkin tools eğitselleri ve yükleme [kılavuzu]("https://catkin-tools.readthedocs.io/en/latest/installing.html")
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
* "~/git" klasör oluşturun. 
* git clone ile repo'yu "~/git" içine çek
* mkdir catkin_ws
* mkdir catkin_ws/src
* cd catkin_ws/src
* ln -sn ~/git/arac ./
* cd ~/catkin_ws
* "catkin build arac"

### SSH ile belge çekme

