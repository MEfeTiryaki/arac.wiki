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
*** Yüklenecek tüm repolar
- git clone "repo_link_here"
- git clone https://bitbucket.org/leggedrobotics/any_common.git

 cd ~
 mkdir catkin_ws
 mkdir catkin_ws/src
 
 ln -sn ~/git/arac ./
 
 cd ~/catkin_ws

 catkin init
 catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
 catkin build arac"
```
Bazı kullanışlı git komutlarını aşağıda verilmiştir.

```sh
catkin clean "package"
```

```sh
catkin build "package" --no-dep
```


## Benzetimi döndürme
```sh
cd ~/catkin_ws 
source devel/setup.bash
roslaunch arac_sim sim.launch
```
Biraz bekleyince Rviz açılmış olmalı. Şimdi ikinci bir terminal açarak 
```sh
rosrun turtlesim turtle_teleop_key 
```
kodunu çalıştırın ve bu terminal seçili olduğu sürece ok tuşlarıyla robotu oynatabilirsiniz



### SSH ile belge çekme

