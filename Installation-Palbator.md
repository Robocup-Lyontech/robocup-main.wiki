# Update apt
```bash
sudo apt-get update && sudo apt-get upgrade
```

# ROS Kinetic install for Palbator
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt install ros-kinetic-desktop-full
```
# Update catkin tools and pip
```bash
sudo apt-get install python-catkin-tools
sudo pip install --upgrade pip

```

# Create specific catkin workspace

```bash
mkdir -p ~/robocup_2020_ws/src
cd ~/robocup_2020_ws
cd src
```

# Updating bashrc
```bash
sudo gedit ~/.bashrc
```
Add those two lines at the end of the file:
```bash
source /opt/ros/kinetic/setup.bash
export OPENPOSE_HOME=/home/astro/openpose
```
Save and close the gedit file. Then, restart a new terminal.

# Test Openpose
To test if Openpose is successfully installed, run the commands [here](https://github.com/Robocup-Lyontech/robocup-main/wiki/Jetson-Xavier-Setup-&-Installation#24-quick-test). If there are issues with Openpose, please refer to [Openpose installation](https://github.com/Robocup-Lyontech/robocup-main/wiki/Installation-Palbator#installation-openpose).

# Install the Kinect drivers
Please follow the following [tutorial](https://github.com/Robocup-Lyontech/robocup-main/wiki/install_kinect_v2) to install the kinect drivers.

If you have issues like that :
```bash
[ERROR] [1596023404.445000234]: [Kinect2Bridge::initDevice] no Kinect2 devices found!
[ERROR] [1596023404.445409299]: [Kinect2Bridge::start] Initialization failed!
[FATAL] [1596023404.533454215]: Failed to load nodelet '/kinect2_bridge` of type `kinect2_bridge/kinect2_bridge_nodelet` to manager `kinect2'
```
Go to your libfreenect2/build directory (where you installed the libfreenect2 earlier) and execute the following command :
```bash
sudo cp ../platform/linux/udev/90-kinect2.rules /etc/udev/rules.d/
```


# Install the Xtion drivers
```bash
sudo apt install -y ros-kinetic-openni2-launch
```
# Download code repositories

Make sure that you have obtained access (contact Jacques) to the three following private repos:

- [robocup_pepper-dialogue_hri](https://github.com/jacques-saraydaryan/robocup_pepper-dialogue_hri)
- [robocup_pepper-object_mng](https://github.com/jacques-saraydaryan/robocup_pepper-object_mng)
- [robocup_pepper-tts_hri](https://github.com/jacques-saraydaryan/robocup_pepper-tts_hri)

Then you can simply execute the following commands:

```bash
# Assuming that you are in the ~/robocup_2020_ws/src directory:
git clone --recursive https://github.com/Robocup-Lyontech/robocup-main.git -b dev_palbator
cd ..
```
To avoid compilation issues for openpose, please follow the instruction [here](https://github.com/Robocup-Lyontech/robocup-main/wiki/Jetson-Xavier-Setup-&-Installation#if-you-face-any-issue-with-faceextractornet-during-the-build-).
```bash
sudo apt install -y ros-kinetic-driver-base ros-kinetic-move-base-msgs ros-kinetic-octomap ros-kinetic-octomap-msgs ros-kinetic-humanoid-msgs ros-kinetic-humanoid-nav-msgs ros-kinetic-camera-info-manager ros-kinetic-camera-info-manager-py ros-kinetic-openslam-gmapping
sudo apt install -y ros-kinetic-navigation ros-kinetic-map-server ros-kinetic-amcl
catkin build openpose_ros_msgs
catkin build darknet_ros_msgs
catkin build openpose_ros_srvs
catkin build robocup_msgs
catkin build convert_2d_to_3d
catkin build
```

# Installation Palbator_devs
Please follow the installation instructions [here](https://github.com/Robocup-Lyontech/Palbator_devs/blob/master/doc/installation.md).

# Installation React app for tablet
Please follow the installation instructions [here](https://github.com/Robocup-Lyontech/robocup_palbator-hri_js#install-dependencies).

# Installation Bbox_3D
Please follow the installation instructions [here](https://github.com/Robocup-Lyontech/bbox_3D/blob/master/README.md#dependencies).

# Installation dependencies for People Management
```bash
sudo pip install dlib==19.19.0
sudo pip install face-recognition==1.3.0
sudo pip install scikit-image webcolors
sudo apt-get install libopencv-dev
```
If you have trouble with Openpose :
in your ``` ~/.bashrc ``` : 
```bash
export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH
export PATH=/usr/local/cuda/bin:$PATH
```
Then go to ```/home/astro/openpose``` and :
```bash
sudo mkdir build && cd build
sudo cmake ..
sudo cmake -j4
```


**Now, you can run the [differents scenarios](https://github.com/Robocup-Lyontech/robocup-main/wiki/Running-Scenarios-Palbator) on the Palbator.**

# Installation Palbator Simulation
If you are working with a simulated Palbator, please follow the instructions [here](https://github.com/Robocup-Lyontech/Palbator_simulation/blob/master/README.md#installation).

# Installation: Nvidia CUDA

See [specific installation procedure](https://github.com/Robocup-Lyontech/robocup-main/wiki/Cuda-Installation).

## Installation: OpenPOSE:

Install Openpose dependencies: https://github.com/CMU-Perceptual-Computing-Lab/openpose/blob/master/doc/prerequisites.md

Install OpenPose itself: https://github.com/CMU-Perceptual-Computing-Lab/openpose/blob/master/doc/installation.md

To check that everything works fine, follow: https://github.com/CMU-Perceptual-Computing-Lab/openpose/blob/master/doc/quick_start.md#quick-start

And look at GPU usage to check that Openpose indeed is using it rather than the CPU:

```bash
watch -n 1 nvidia-smi
```

Then follow Jacques's instructions on https://github.com/jacques-saraydaryan/ros-openpose and fo the following fix:

- Line 318 in ~/pepper_ws/src/ros-openpose/openpose_ros_node/src/openpose_ros_node.cpp :
change "FaceExtractor" into "FaceExtractorNet" or it does not build (see issue on original repository:
https://github.com/ildoonet/ros-openpose/issues/3)

## Source the stuff (put this in your .bashrc)

```bash
# Lines specific to ROS
source /opt/ros/kinetic/setup.bash

# Lines specific to Robocup Catkin Workspace
source ~/pepper_ws/src/devel/setup.bash

# Lines specific to Pepper
export PYTHONPATH=~/pepper_ws/softbank_softs/sdks/pynaoqi-python2.7-2.5.5.5-linux64/lib/python2.7/site-packages:$PYTHONPATH

# Lines specific to CUDA
export PATH=/usr/local/cuda-10.1/bin:/usr/local/cuda-10.1/NsightCompute-2019.1${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda-10.1/lib64\${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
export CUDA_HOME=/usr/local/cuda

# Lines specific to OPENPOSE
export OPENPOSE_HOME=~/pepper_ws/src/robocup-main/openpose
```
---------------
Highly WIP from here on
---------------


# Pour tester:

## Changer le chemin absolu dans fichier de config : imgtest_folder: "/home/astro/robocup2019/src/robocup_pepper-people_mng/people_mng/ros_people_mng_node/data"
./robocup_pepper-people_mng/people_mng/ros_people_mng_node/config/common_people_mng.yaml

# Pour tester la People Detection

roslaunch ros_people_mng_node people_mng.launch
rosrun ros_people_mng_node PeopleMngNodeTestAction.py

# Pour tester l'Object Detection

roslaunch darknet_ros darknet_ros.launch

roslaunch object_management darknet_ros.launch

Jouer avec les noms de fichiers dans le launch.

# Ça devrait afficher l'outil de People recognition avec les fichiers d'exemple qui vont bien.

# Pour tester la Navigation

```bash
roscore

# Pour PC et Pepper CPE Lyon
roslaunch pepper_bringup pepper_full.launch nao_ip:=192.168.1.20 roscore_ip:=localhost network_interface:=wlp3s0

roslaunch pepper_bringup pepper_full.launch nao_ip:=192.168.42.200 roscore_ip:=localhost network_interface:=wlo1

# Pour PC et Pepper INSA Lyon
roslaunch pepper_bringup pepper_full.launch nao_ip:=192.168.0.2 roscore_ip:=localhost network_interface:=wlo1

# Pour Pepper CPE Lyon
roslaunch navigation_manager navigation_mng_overall.launch nao_ip:=192.168.1.20
# Pour Pepper INSA Lyon
roslaunch navigation_manager navigation_mng_overall.launch nao_ip:=192.168.0.2


roslaunch navigation_manager navigation_mng_overall.launch nao_ip:=192.168.42.200

# scan_topic:=/pepper_robot/naoqi_driver/sudo apt-get install libopencv-devlaser front_sonar:=/pepper_robot/naoqi_driver/sonar/front pcl_topic:=/pepper_robot/naoqi_driver/camera/depth/image_raw odom_topic:=/pepper_robot/naoqi_driver/odom
```

# Note : si tu copies tous les fichiers directement via clef USB, ...

Ils risquent de ne plus être exécutable ! Et déclencher l'erreur:

> ERROR: cannot launch node of type [pepper_pose_for_nav/MoveHeadPosition.py]: can't locate node [MoveHeadPosition.py] in package [pepper_pose_for_nav]
> ERROR: cannot launch node of type [pepper_pose_for_nav/ChangeCollisionDistance.py]: can't locate node [ChangeCollisionDistance.py] in package [pepper_pose_for_nav]
> ERROR: cannot launch node of type [pepper_pose_for_nav/DisableExternalCollision.py]: can't locate node [DisableExternalCollision.py] in package [pepper_pose_for_nav]
> ERROR: cannot launch node of type [pepper_door_open_detector/OpeningDoorDetectorSonar.py]: can't locate node [OpeningDoorDetectorSonar.py] in package [pepper_door_open_detector]
> ERROR: cannot launch node of type [navigation_manager/NavigationManager.py]: can't locate node [NavigationManager.py] in package [navigation_manager]

Pour que tous les .py soient de nouveaux exécutables, cd dans le src et balance en ligne de commande:

```
find ./ -name "*.py" -exec chmod +x {} \;
```

# Deps

Door detection DEPENDS ON World Mng
World Mng DEPENDS ON Darknet Ros
Darknet Ros DEPENDS ON convert_2d_to_3d


robocup_pepper-object_mng DEPENDS ON robocup_darknet_gateway
robocup_darknet_gateway DEPENDS ON darknet_ros
robocup_general_mng DEPENDS ON robocup_pepper-tts_hri AND robocup_pepper-dialogue_hri

# Pepper Simulation

First install these packages:

```bash
sudo apt install -y ros-kinetic-tf2-*
```


# Trying to run the general Mng

Test des launch du general_manager:

```
roslaunch general_mng gprs.launch
```

- Error: File "/home/xia0ben/pepper_ws/src/robocup_pepper-world_mng/map_manager/scripts/MapManager.py", line 4, in <module>, ImportError: No module named rospy_message_converter
> Solved by: sudo apt install ros-kinetic-rospy-message-converter
> TODO: Note dependency somewhere...

- Error: File "/home/xia0ben/pepper_ws/src/robocup_pepper-people_mng/people_mng/ros_people_mng_node/scripts/process/DisplayMetaData.py", line 8, in <module> import webcolors ImportError: No module named webcolors
> Solved by: pip install --user webcolors
> TODO: Note dependency somewhere...

- Error: File "/home/xia0ben/pepper_ws/src/ros_face_recognition/scripts/PeopleFaceIdentification_simple.py", line 22, in <module> import face_recognition ImportError: No module named face_recognition
> Solved by: pip install --user face_recognition
> TODO: Note dependency somewhere...

- Error: Diverse files not found, like darknet_ros_model_elo.yaml
> Solved by creating symlink: ln -sf /home/xia0ben/pepper_ws/data/darknet_data /home/xia0ben/pepper_ws/src/robocup_darknet_gateway/darknet_gateway_config/config/darknet_data

- Error: Caffe trained model file not found: /home/xia0ben/pepper_ws/src/openpose/models/pose/coco/pose_iter_440000.caffemodel.
> The models are not automatically downloaded during openpose build, one must execute: ./openpose/models/getModels.sh

- Error: Couldn't open file: /home/xia0ben/pepper_ws/src/robocup_darknet_gateway/darknet_gateway_config/config/darknet_data/darknet.cfg
> In darknet_data folder, the files are not properly named in darknet_ros_model_elo.yaml: change "darknet.cfg" to "yolov2-tiny.cfg" and "darknet.weights" to "yolov2-tiny.weights"

- Error: File "/home/xia0ben/pepper_ws/src/robocup_pepper-world_mng/map_manager/scripts/MapManager.py", line 118, in loadInterestPoint, dirs = os.listdir(self.CONFIG_PATH), OSError: [Errno 2] No such file or directory: '/home/astro/catkin_robocup2018/data/world_mng/interest_points/'
> Solved by adding parameter "confPath" in "gprs.launch":
<arg name="mapManagerConfPath" default="/home/xia0ben/pepper_ws/data/world_mng/interest_points/" />
<node pkg="map_manager" type="MapManager.py" name="map_manager" required="false" output="screen">
    <param name="confPath" value="$(arg mapManagerConfPath)"/>
</node>

- Problem: People Manager does not receive camera images
> Solved by changing in ./people_mng/ros_people_mng_node/launch/people_mng.launch:
-    <arg name="camera_topic_manager" value="/pepper_robot/naoqi_driver/camera/front/image_raw"/>
+    <arg name="camera_topic_manager" value="/pepper_robot/camera/front/image_raw"/>
