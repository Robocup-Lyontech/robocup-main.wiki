# Content 
* [Jetson Xavier first setup](https://github.com/Robocup-Lyontech/robocup-main/wiki/Jetson-Xavier-Setup-&-Installation#jetson-xavier-first-setup)
* [Installation of all packages and dependencies](https://github.com/Robocup-Lyontech/robocup-main/wiki/Jetson-Xavier-Setup-&-Installation#installation-of-all-packages-and-dependencies)
* [Tips and tricks for the Jetson Xavier use](https://github.com/Robocup-Lyontech/robocup-main/wiki/Jetson-Xavier-Setup-&-Installation#tips-and-tricks)

# Jetson Xavier first setup

You will need first to create a Nvidia Developer account [here](https://login.nvgs.nvidia.com/v1/create-account?key=eyJhbGciOiJIUzI1NiJ9.eyJzZSI6InlVSEEiLCJpZCI6bnVsbCwidG9rZW5JZCI6IjI3MjI5OTg2MTc5NzI0MTgwMyIsIm90IjoiMjcyMjk5ODYxOTQyOTkyOTgwIiwiaWF0IjoxNTk1OTQ0MjM0fQ.Mulaueq7thjlfARC8U_EIWts6t6nZeNPwzYNGDSsdo0&client_id=144130921702884231&prompt=create&context=initial&theme=Light&preferred_nvidia=true&locale=fr-FR)

To flash a Jetson Xavier, refer to the instructions on this [page](https://docs.nvidia.com/sdk-manager/install-with-sdkm-jetson/index.html)

**In order to make it compatible with our software, please follow the two instructions below**

* In the Step 1 : **uncheck** "Host Machine"
* In the Step 1 : Target OS must be **Jetpack 4.3** (V4.4 contains a too much recent CuDNN version)

In some cases, the installation can be long. Don't panic! :upside_down_face: 


# Installation of all packages and dependencies 

Once the Jetson Xavier is fully flashed and the OS is ready to go. You can start the installation of all the packages and the dependencies needed for the Robocup-Lyontech repo.

Please, be sure that the OS version of the Jetson is JetPack **4.3**. 
You can check it by typing ` apt-cache show nvidia-jetpack | grep Version` in a terminal

## 1. Environment Variables and symbolic links setup

```bash
echo "export LIBRARY_PATH=/usr/local/cuda-10.0/lib64:$LIBRARY_PATH" >> ~/.bashrc
echo "export OPENPOSE_HOME=$HOME/openpose" >> ~/.bashrc
sudo ln -s /usr/include/opencv4/ /usr/include/opencv
source ~/.bashrc
```
## 2. Openpose Installation


### 2.1 Cmake upgrade
*Only is your cmake version is < 3.12.2*, checked with `cmake --version`
From your $HOME directory, in a terminal : 
```bash
wget http://www.cmake.org/files/v3.12/cmake-3.12.2.tar.gz
tar -xvzf cmake-3.12.2.tar.gz 
cd cmake-3.12.2/
./configure 
make -j8
sudo make install
```
You can check the correct upgrade of cmake by typing in a new terminal `cmake --version`.
The output must be cmake 3.12.2

### 2.2 Openpose dependencies

In a terminal, type:
```bash
sudo apt-get install -y libboost-dev libboost-all-dev libgflags-dev libgoogle-glog-dev liblmdb-dev libatlas-base-dev liblmdb-dev libblas-dev libatlas-base-dev libprotobuf-dev libleveldb-dev libsnappy-dev libhdf5-serial-dev protobuf-compiler gfortran python-pip
```

### 2.3 Openpose installation
```bash 
cd $HOME
git clone https://github.com/simonernst/openpose -b jetson_palbator
cd openpose 
cd models && sh getModels.sh && cd ..
mkdir build && cd build && cmake ..
make -j8 
sudo make -j8 install
```
### 2.4 Quick test
```bash
cd $HOME/openpose
./build/examples/openpose/openpose.bin --video examples/media/video.avi
```

## 3. ROS installation

Please follow the ROS tutorial for installing ROS Melodic [here](http://wiki.ros.org/melodic/Installation/Ubuntu)

## 4. Robocup main dependencies installation

### 4.1 Dependencies installation
```bash
sudo apt install -y ros-melodic-driver-base ros-melodic-openslam-gmapping ros-melodic-costmap-2d ros-melodic-people-msgs ros-melodic-move-base ros-melodic-backward-ros ros-melodic-four-wheel-steering-msgs ros-melodic-object-recognition-msgs ros-melodic-urdf-geometry-parser ros-melodic-rospy-message-converter ros-melodic-move-base-msgs ros-melodic-octomap ros-melodic-octomap-msgs ros-melodic-camera-info-manager ros-melodic-camera-info-manager-py ros-melodic-ros-numpy libboost-python-dev libboost-filesystem-dev libboost-system-dev libboost-thread-dev python-setuptools python-gobject python-gtk2 graphviz doxygen python-sphinx ros-melodic-navigation ros-melodic-map-server ros-melodic-amcl python-catkin-tools python-rosdep
```
```bash
pip install --upgrade pip
pip install face_recognition webcolors
```

### 4.2 NodeJS installation
```bash
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### 4.3 Mimic installation
Please follow the instructions from [Palbator_devs](https://github.com/Robocup-Lyontech/Palbator_devs/blob/master/doc/installation.md)

### 4.4 Kinect setup

#### 4.4.1 Libfreenect2
```bash
sudo apt-get install build-essential cmake pkg-config
sudo apt-get install libusb-1.0-0-dev
sudo apt-get install -y libturbojpeg0-dev
sudo apt-get install -y libglfw3-dev
sudo apt-get install -y libva-dev libjpeg-dev
sudo apt-get install libopenni2-dev
```
```bash
git clone https://github.com/OpenKinect/libfreenect2
cd libfreenect2
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/freenect2 -DENABLE_CXX11=ON -DCUDA_PROPAGATE_HOST_FLAGS=off
make -j8
sudo make install
sudo cp ../platform/linux/udev/90-kinect2.rules /etc/udev/rules.d/
```
If an issue pops out regarding */usr/bin/ld: cannot find -lcudart_static*, 
Do `export LDFLAGS=-L/usr/local/cuda-10.0/lib64` and restart at the cmake step :wink:

For some weird reasons on OpenGL, it's not possible to test it directly. But the final test of the Kinect setup will be done after the ROS package installation

#### 4.4.2 Kinect ROS
```bash
cd $HOME
mkdir -p kinect_ws/src && cd kinect_ws/src
git clone https://github.com/simonernst/iai_kinect2 -b opencv4
git clone https://github.com/simonernst/vision_opencv -b melodic
sudo rosdep init
sudo apt install ros-melodic-opencv-apps
rosdep update
rosdep install -r --from-paths .
cd ~/kinect_ws
catkin_make
```
To test :
```bash
source devel/setup.bash
roslaunch kinect2_bridge kinect2_bridge.launch
```
If any error pops out : 
```bash
cd $HOME/libfreenect2/build && sudo cp ../platform/linux/udev/90-kinect2.rules /etc/udev/rules.d/
```
Then replug the Kinect and retry the launch.

### 4.5 Scikit-image setup
**scikit-image must not be install from pip directly. It has to be built from sources**
```bash
cd $HOME
git clone https://github.com/scikit-image/scikit-image -b v0.13.x
cd scikit-image
pip install -r requirements.txt
pip install .
pip install scikit-learn shapely
```

To test the correct installation, in a new terminal, type:
`python -c "import skimage"`

## 5. Robocup main Build

```bash
cd $HOME
mkdir -p robocup_main_ws/src
cd robocup_main_ws/src
git clone --recursive https://github.com/Robocup-Lyontech/robocup-main -b dev_palbator_jetson
cd ~/robocup_main_ws/
catkin build openpose_ros_msgs
catkin build darknet_ros_msgs
catkin build openpose_ros_srvs
catkin build robocup_msgs
catkin build convert_2d_to_3d
catkin build
```
###### If you face any issue with FaceExtractorNet during the build :
```bash
sed -i 's/op::FaceExtractorNet/op::FaceExtractor/gI' src/robocup-main/ros-openpose/openpose_ros_node/src/openpose_ros_node.cpp 
```

Everything should be up and running, bravo ! :1st_place_medal: 

### 5.1 Adding Darknet weights for YCB objects

```bash
cd ~/robocup_main_ws/src/robocup-main/darknet_ros/darknet_ros/yolo_network_config/weights
wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --quiet --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id=1Yroih50UpGGcPPjbN8Cd14L7mLuVW8_o' -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/\1\n/p')&id=1Yroih50UpGGcPPjbN8Cd14L7mLuVW8_o" -O yolov3-ycb.weights && rm -rf /tmp/cookies.txt
```



# Tips and tricks

## Max performance mode (MAXN mode)
In a terminal, type
```bash
sudo nvpmodel -m 0
sudo jetson_clocks
```

## Useful links

* [Master links for Jetson Xavier](https://forums.developer.nvidia.com/t/links-to-jetson-agx-xavier-resources-wiki/64659)
* [Jetson forums](https://forums.developer.nvidia.com/c/agx-autonomous-machines/jetson-embedded-systems/jetson-agx-xavier/75)
* [Jetson wiki](https://elinux.org/Jetson_AGX_Xavier)