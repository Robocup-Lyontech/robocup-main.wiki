# Tutoriels for using the kinect v2 under Ubuntu 16.04

The Kinect 2 will be use for the open platform for the robocup 2020.

## Install the driver and the library

### Install all the required tools with Cuda

First check your Cuda version. If you have the standard installation (master), you should have the Cuda 8.0.

```bash
cat /usr/local/cuda/version.txt
```

Answer should be :
> CUDA Version 8.0.61

Then go to [the cuda 8.0 download page](https://developer.nvidia.com/cuda-80-ga2-download-archive), choose the followed options and download the "Base Installer".

![Option for Cuda download](../Images/download_cuda_sh.png)

You should have a file named : "**cuda_8.0.61_375.26_linux.run**" (about 1.5G). Put it in the "~/" directory.

then follow this instructions :

```bash
sudo sh cuda_8.0.61_375.26_linux.run


...

Do you accept the previously read EULA?
accept/decline/quit: accept

Install NVIDIA Accelerated Graphics Driver for Linux-x86_64 375.26?
(y)es/(n)o/(q)uit: n

Install the CUDA 8.0 Toolkit?
(y)es/(n)o/(q)uit: y

Enter Toolkit Location
 [ default is /usr/local/cuda-8.0 ]:

Do you want to install a symbolic link at /usr/local/cuda?
(y)es/(n)o/(q)uit: y

Install the CUDA 8.0 Samples?
(y)es/(n)o/(q)uit: y

Enter CUDA Samples Location
 [ default is /home/astro ]:

```

You should have a message confirming that the install (Toolkit and Samples) is properly finished.

```bash
===========
= Summary =
===========

Driver:   Not Selected
Toolkit:  Installed in /usr/local/cuda-8.0
Samples:  Installed in /home/astro

Please make sure that
 -   PATH includes /usr/local/cuda-8.0/bin
 -   LD_LIBRARY_PATH includes /usr/local/cuda-8.0/lib64, or, add /usr/local/cuda-8.0/lib64 to /etc/ld.so.conf and run ldconfig as root

To uninstall the CUDA Toolkit, run the uninstall script in /usr/local/cuda-8.0/bin

Please see CUDA_Installation_Guide_Linux.pdf in /usr/local/cuda-8.0/doc/pdf for detailed information on setting up CUDA.

***WARNING: Incomplete installation! This installation did not install the CUDA Driver. A driver of version at least 361.00 is required for CUDA 8.0 functionality to work.
To install the driver using this installer, run the following command, replacing <CudaInstaller> with the name of this run file:
    sudo <CudaInstaller>.run -silent -driver
```

The warning is due to the fact that we don't reinstall the cuda driver (there are already installed on the computer).

### Install the freenect library

Now we will create a install script to simplify installation :

```bash
cd
touch install_freenect2.sh
nano install_freenect2.sh
```
/!\ This is for Ubuntu 16.04. For 17.04 and newer, only replace the line for TurboJPEG by :

```
sudo apt-get install libturbojpeg0-dev
```

Copy/paste this code inside :

```bash
#!/bin/bash

#script to install freenect2 (use kinect 2 on ubuntu 16.04)

#Download libfreenect2 source
git clone https://github.com/OpenKinect/libfreenect2.git
cd libfreenect2

#Install build tools
sudo apt-get install build-essential cmake pkg-config

#Install libusb. The version must be >= 1.0.20.
sudo apt-get install libusb-1.0-0-dev

#Install TurboJPEG
sudo apt-get install libturbojpeg libjpeg-turbo8-dev

#Install OpenGL
sudo apt-get install libglfw3-dev

#Install OpenNI2
sudo apt-get install libopenni2-dev

#Build
mkdir build
cd build
cmake .. -DENABLE_CXX11=ON -DCUDA_PROPAGATE_HOST_FLAGS=off
make
make install
```

Save and exit.

You can now launch the command :

```bash
sudo sh install_freenect2.sh
```

This script will clone the required library "libfreenect2" and install/update all the required package. Than it will build example we will test later.

Once finished, connect the kinect.

/!\ It should be connected on an USB 3.0 port (blue one).

Than you can run :

```bash
lsusb | grep Microsoft
```

You should see at least 2 Microsoft Corp. If not, check the port (USB 3) or reboot the computer with the kinect conected.

To test if the installation is correct, you can launch the example script :

```bash
sudo ./libfreenect2/build/bin/Protonect
```

Here is what you should see :

![Option for Cuda download](../Images/test_result.png)

## Use the kinect with ROS

For using the kinect 2 with ROS, you just have to follow this [tutorial](https://github.com/code-iai/iai_kinect2)

If you have followed the previous point (install freenect2) you can start directly at "Install -> 4.Clone this repository..."

Enjoy =)