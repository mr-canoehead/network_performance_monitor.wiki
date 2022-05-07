<p align="center"><img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="20%"></p>

# A message from the author: The Wiki is currently being updated to reflect recent changes to the installation procedure. Please defer new installations until the edits are complete; I will remove this message after successful testing of the revised installation procedure. (07 May 2022)

Note: for CentOS or Fedora installations please refer to the page [Install and configure CentOS or Fedora](https://github.com/mr-canoehead/network_performance_monitor/wiki/Install-and-configure-CentOS-or-Fedora). For Debian installations please refer to [Install and configure Debian](https://github.com/mr-canoehead/network_performance_monitor/wiki/Install-and-configure-Debian)

## Download and install Raspberry Pi OS

The project has been tested with <b>Raspberry Pi OS (64 bit) Lite 2022-04-04</b>. Download the official Raspberry Pi OS Lite image:
https://www.raspberrypi.org/downloads/raspberry-pi-os/

<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="2%"><b> Note: do not use the Desktop version of Raspberry Pi OS</b>; it has many 'tweaks' that may make it incompatible with this project. Since this project is intended to be run 'headless', a desktop environment is not needed.

### Prepare the SD card
Write the Raspberry Pi OS image to the SD card using your preferred tool. I recommend using the Raspberry Pi Imager: 

https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/

## Initial setup
After inserting the SD card in the Raspberry Pi, apply power. During the first boot you will be prompted to create a new user account. All subsequent installation steps will be done using the new user account.

## Run the Raspberry Pi OS configuration tool

`sudo raspi-config`

Perform the following configuration steps in raspi-config:

```
1 System Options
	S4 Hostname (optional)
	S5 Boot / Auto Login (Choose B1 Console)
3 Interface Options
	I2 SSH (Enable SSH server)
5 Localisation Options
	L1 Locale (I choose en_US.UTF-8 UTF-8)
	L2 Timezone
	L3 Keyboard
6 Advanced Options
	A1 Expand Filesystem
	A4 Network Interface Names (Enable Predictable Network Interface Names)

Select 'Finish' to complete the configuration process, and reboot the Pi
```

<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="2%">
<b>Note: you <i>must</i> enable Predictable Network Interface Names</b>. If you don't, the network interface names may change depending on the order in which they are detected during boot, and their names may change when they are moved to non-default network namespaces. This will cause the Network Performance Monitor system to fail. Enabling Predictable Interface Names ensures that the interface names remain consistent across reboots and across network namespaces.
<br>
<br>

### Install `git`
We'll use `git` to download the project files from the repository:

`sudo apt install -y git`

### Clone the project repository

`git clone https://github.com/mr-canoehead/network_performance_monitor.git`

### Rename the integrated network interfaces

The integrated network interfaces on Raspberry Pi devices (typically named 'eth0' and 'wlan0') do not get assigned predictable names even though the 'Predictable Network Interface Names' setting is enabled. This may result in the names of those interfaces changing across reboots (e.g. instead of 'wlan0', the wireless network interface may be named 'wlan1'). To force a rename of these interfaces using predictable names, run the following script:

```
sudo ./network_performance_monitor/netperf/tools/predictable_net_names.sh
```
The script creates udev rules which rename the integrated network interfaces using predictable names.

### Reboot the Raspberry Pi

```
sudo reboot
```
After rebooting, verify that the integrated network interfaces are now assigned predictable names:

```
ip link show
```
Instead of `eth0` and `wlan0`, you should now see interface names similar to `enxdca6328d7171` (integrated Ethernet interface) and `wlxdca6328d7172` (integrated wireless interface).


### Update Raspberry Pi OS:

```
sudo apt update
sudo apt upgrade
```

## Disable configuration of the wireless interface
Raspberry Pi OS is configured to manage wireless interfaces. We need to disable the services associated with wireless interface management so that they do not conflict with the Network Performance Monitor interface configuration process.

Run the following command to prevent the `wpa_supplicant` service from starting:

`sudo systemctl mask wpa_supplicant.service`

To prevent the `dhcpcd` service from managing the wireless interface, edit `/etc/dhcpcd.conf`:

`sudo nano /etc/dhcpcd.conf`

Add a line to prevent `dhcpcd` from configuring the integrated wireless interface, e.g.:

`denyinterfaces wlxdca6328d7172`

Note: be sure to use the correct wireless interface name on your system, as shown using the `ip link show` command.

If you are using additional wireless interfaces with your system, add them to this line (space separated). I have an additional USB 3 WiFi adapter connected to my system, my configuration line looks like this:

`denyinterfaces wlxdca6328d7172 wlxf48ceb9b7044`



<hr>

[<b>Proceed to the next step: Prepare a USB flash drive</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Prepare-a-USB-flash-drive)