# Content 
* [Jetson Xavier first setup](https://github.com/Robocup-Lyontech/robocup-main/wiki/Jetson-Xavier-Setup-&-Installation#jetson-xavier-first-setup)
* [Installation of all packages and dependencies](https://github.com/Robocup-Lyontech/robocup-main/wiki/Jetson-Xavier-Setup-&-Installation#installation-of-all-packages-and-dependencies)
* [Tips and tricks for the Jetson Xavier use](https://github.com/Robocup-Lyontech/robocup-main/wiki/Jetson-Xavier-Setup-&-Installation#tips-and-tricks)

# Jetson Xavier first setup

You will need first to create a Nvidia Developer account [here](https://login.nvgs.nvidia.com/v1/create-account?key=eyJhbGciOiJIUzI1NiJ9.eyJzZSI6InlVSEEiLCJpZCI6bnVsbCwidG9rZW5JZCI6IjI3MjI5OTg2MTc5NzI0MTgwMyIsIm90IjoiMjcyMjk5ODYxOTQyOTkyOTgwIiwiaWF0IjoxNTk1OTQ0MjM0fQ.Mulaueq7thjlfARC8U_EIWts6t6nZeNPwzYNGDSsdo0&client_id=144130921702884231&prompt=create&context=initial&theme=Light&preferred_nvidia=true&locale=fr-FR)

To flash a Jetson Xavier, refer to the instructions on this [page](https://docs.nvidia.com/sdk-manager/install-with-sdkm-jetson/index.html)

**In order to make it compatible with our software, please follow the two instructions below**

* In the Step 1 : **uncheck "Host Machine"**
* In the Step 1 : Target OS must be **Jetpack 4.3** (V4.4 contains a too much recent CuDNN version)

In some cases, the installation can be long. Don't panic!


# Installation of all packages and dependencies 

Once the Jetson Xavier is fully flashed and the OS is ready to go. You can start the installation of all the packages and the dependencies needed for the Robocup-Lyontech repo.

Please, be sure that the OS version of the Jetson is JetPack **4.3**. 
You can check it by typing ` apt-cache show nvidia-jetpack | grep Version` in a terminal





# Tips and tricks

