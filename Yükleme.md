# Yükleme

## Ubuntu

## ROS Kinetics

## Gazebo 

## Catkin tools
### Neden catkin_tools
 _catkin_tools_ ROS boyununca geliştirilmiş bir derleyicidir. Temel olarak küçük birimlere bölünmüş büyük çaplı yazılımları geliştirilmesinde kolaylık sağladığını söyleyebiliriz.

### Yükleme 
Aşağıda gerekli adımlar özetlenmiştir. Yükleme yöntemini daha ayrıntılı olarak görmek isterseniz, Catkin_tools'un kendi eğitselleri ve yükleme [kılavuzunu](https://catkin-tools.readthedocs.io/en/latest/installing.html) izleyebilirsiniz. 

Terminalinize aşağıdakileri yapıştırın.
```sh
 sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
 wget http://packages.ros.org/ros.key -O - | sudo apt-key add 
```
Yukarıdakileri çalıştıktan sonra apt_get install ile catkin_tools'u yükleyebilirsiniz.
```sh
* sudo apt-get update
* sudo apt-get install python-catkin-tools
```

## Github 
### Git nasıl kullanılır
```sh
 mkdir ~/git
 cd ~/git
```
Yüklenecek tüm repolar
```sh
- git clone "repo_link_here"
- git clone https://bitbucket.org/leggedrobotics/any_common.git
```
Ardından catkin çalışma ortamınızı oluşturunuz. Biz burada catkin_ws adını verdik ama siz başka ad koyabilirsiniz. Çoğunlukla birden fazla proje üzerinde çalışırken her biri için ayrı çalışma ortamınızın olmasının yararı var.
```sh
 cd ~
 mkdir catkin_ws
 mkdir catkin_ws/src
```
ilgili boğçaları çalışma ortamınızın kaynaklarına(src) ekleyin 
```sh
 ln -sn ~/git/"ilgili_bohça" catkin_ws/src/
```
Sonrasında çalışma ortamınızı başlatmak için aşağıdaki kodları çalıştırın
```sh
 cd ~/catkin_ws
 catkin init
 catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
 catkin build arac"
```
### Birtakım kullanışlı kodlar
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

