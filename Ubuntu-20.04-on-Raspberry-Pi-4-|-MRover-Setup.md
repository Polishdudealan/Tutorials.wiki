# CURRENTLY DOES NOT WORK WITH MOTEUS LIBRARIES

# Requirements
Raspberry Pi 4 Model B (2G+ RAM) \
64-bit Ubuntu Server 20.04.5 LTS image (Available through Raspberry Pi Imager or on the Ubuntu page)

# Start
Start with this tutorial first: \
[Ubuntu Server on Raspberry Pi](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#1-overview)\
This tutorial will add on / modify those instructions. This will also go over installing compatible versions of ros-noetic and moteus libraries. A desktop is not recommended for the Pi so the desktop installation can be skipped. Balena Etcher can also be used to flash the SD card - find the OS image [here](https://ubuntu.com/download/server#downloads).

# Versions
Specific version of things are required for everything to install and work correctly. Ubuntu should come with these versions installed correctly. Check with `program --version`.
1. OS architecture == aarch64 (check with `uname -m')
   - If you see armhf this means you have the 32-bit version of the operating system. 
2. Python >= 3.7 (check with `python3 --version`)
3. Pip >= 22 (check with `python3 -m pip --version`)
   - Double check this as having the wrong pip version will cause moteus-pi3hat install problems

# Internet
You can edit the network settings to set up internet in 3 ways.
1. If using the Raspberry Pi Imager, edit the wireless LAN settings. (Bottom right gear icon). This will only work for networkds/SSID's that have passwords.
2. After flashing the SD card, edit the `network-config` file. 
3. Once on the PI edit the netplan file with `sudo nano /etc/netplan/50-cloud-init.yaml`. Add SSID and password. For networks without passwords, add the network as so `"network":{}`, without the password field below. After changing the netplan file, run `sudo netplan apply` to apply changes and connect. After setup, wifi should connect automatically.
4. Use an ethernet cable (see above tutorial).

# Ros-noetic and catkin
Follow the tutorial for installing ros-noetic and setting up the mrover-ros repo on Ubuntu 20.04 located [here](https://github.com/umrover/mrover-ros/wiki/2.-Install-ROS).
## Important
(For Raspberry Pi's with 2G or less of RAM) Do not run `catkin build`. The default build command will attempt to use all processor cores on the Raspberry Pi to speed up building. At least for the mrover package this WILL cause the Pi to run out of memory. Instead run `catkin build -j 1`. The `-j` options specifies the maximum amount of jobs to start - essentially it limits the amount of cores the build process can use. Keep in mind when building on Pi's with more memory. You can also keep track of memory usage on the Pi by opening another terminal and using the command `top`.

## Flags
Flags can be added to the build process by invoking the `--cmake-args` argument. \
For example the command `catkin build -j1 --cmake-args -D TEST_FLAG=raspi4` will create the variable `TEST_FLAG` with value "raspi4" as part of the build context. It can be accessed in the CMakeLists.txt file and printed out to console like so: `message("test message: ${TEST_FLAG}")`\
Flags like these will stay until overwritten. This means if the following command is run `catkin build -j1 --cmake-args -D TEST_FLAG=` without the TEST_FLAG variable set, the last set value of TEST_FLAG will be used.

# Moteus
Install moteus with `python3 -m pip install moteus`.\
Install moteus-pi3hat with `python3 -m pip install moteus-pi3hat`.\
If you run into an issue with installing the pi3hat library, check your pip version as mentioned earlier in this tutorial.