# Requirements
Raspberry Pi 4 Model B (2GB+ is recommended)\
Micro SD Card (32GB+ recommended)\
Computer with SD card slot\
Micro SD card adapter (To SD card or usb)\
Flashing tool like [Raspberry Pi Imager](https://www.raspberrypi.com/software/) or [Balena Etcher](https://www.balena.io/etcher/) 

# Start
Be wary using the RPi imager. 64-bit buster is NOT the default buster image on the Raspberry Pi Imager. \
Download 64-bit image from [here](https://downloads.raspberrypi.org/raspios_arm64/images/raspios_arm64-2021-05-28/). 

# Flashing
Use your preferred flashing tool to flash the image to the SD card. If flashing using a windows machine, windows will attempt to open the SD card as a drive. Sometimes this resets after flashing and windows re-enumerates it as a drive or fails to find the old drive. Basically just ignore the windows file system while flashing. Once RPi Imager or Balena Etcher say the flashing is done and the SD card can be ejected, then you are done.

## Using RPi Imager
You can configure WiFi and SSH settings as part of the flashing process. Click the gear icon in the bottom right. This will work for regular private networks and hotspots. This will not work for unsecured networks (no password) or wpa2 enterprise networks such as MWireless or Eduroam.

# Internet
You can edit the network settings to set up internet in 3 ways.
1. If using the Raspberry Pi Imager, edit the wireless LAN settings. (Bottom right gear icon). This will only work for networkds/SSID's that have passwords. Michigan WiFi will not work (MWireless or Eduroam).
2. After flashing the SD card, edit the `network-config` file. 
3. Once on the PI edit the netplan file with `sudo nano /etc/netplan/50-cloud-init.yaml`. Add SSID and password. For networks without passwords, add the network as so `"network":{}`, without the password field below. After changing the netplan file, run `sudo netplan apply` to apply changes and connect. After setup, wifi should connect automatically.
4. Use an ethernet cable (see above tutorial).
 
