**Turtle Benzetimini Çalıştırma**
1. Adım 
```
catkin build arac
```
Not: Catkin çalışma ortamının altında herhangi bir yerden çalıştırılabilir.

2. Adım 

Catkin çalışma ortamını source'layın. 

```
cd ~/catkin_ws/
source devel/setup.bash
```

3. Adım

roslaunch arac_sim sim.launch

4. Adım
Yeni bir terminal açın.
4.1 

```
source devel/setup.bash

```
4.2

```
rosrun turtlesim turtle_teleop_key
```
Not: Aracı hareket ettirmek için terminal ekranından ok tuşlarını kullanın, RVIZ'e gitmeyin.