Note: for CentOS or Fedora installations please refer to the page [Install and configure CentOS or Fedora](https://github.com/mr-canoehead/network_performance_monitor/wiki/Install-and-configure-CentOS-or-Fedora). For Debian installations please refer to [Install and configure Debian](https://github.com/mr-canoehead/network_performance_monitor/wiki/Install-and-configure-Debian)

## Download and install Raspberry Pi OS

The project has been tested with <b>Raspberry Pi OS (32-bit) Lite 2020-05-27</b>. Download the official Raspberry Pi OS Lite image:
https://www.raspberrypi.org/downloads/raspberry-pi-os/

<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="2%"><b> Note: do not use the Desktop version of Raspberry Pi OS</b>; it has many 'tweaks' that may make it incompatible with this project. Since this project is intended to be run 'headless', a desktop environment is not needed.

### Prepare the SD card
Write the Raspberry Pi OS image to the SD card using your preferred tool. I recommend using the Raspberry Pi Imager: 

https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/

## Initial setup
After inserting the SD card in the Raspberry Pi, apply power and boot to the console. The login name is `pi` and the default password is `raspberry`

## Disable configuration of the wireless interface
Raspberry Pi OS is configured to manage wireless interfaces. We need to disable the services associated with wireless interface management so that they do not conflict with the Network Performance Monitor interface configuration process.

Run the following command to prevent the `wpa_supplicant` service from starting:

`sudo systemctl mask wpa_supplicant.service`

To prevent the `dhcpcd` service from managing the wireless interface, edit `/etc/dhcpcd.conf`:

`sudo nano /etc/dhcpcd.conf`

Add the following line:

`denyinterfaces wlan0`

Note: if you are using additional wireless interfaces with your system, add them to this line (space separated). I have an additional USB 3 WiFi adapter connected to my system, my configuration line looks like this:

`denyinterfaces wlan0 wlxf48ceb9b7044`

## Run the Raspberry Pi OS configuration tool

`sudo raspi-config`

Perform the following configuration steps in raspi-config:

```
1 Change User Password
2 Network Options
	N1 Hostname (optional)
	N3 Network interface names - Enable/Disable predictable network interface names
		- Would you like to enable predictable network interface names?
		- Choose <Yes>

3 Boot Options
	B1 Desktop / CLI
		Choose B1 Console

4 Localisation Options
	I1 Change Locale
		- I choose en_US.UTF-8 UTF-8
	I2 Change Timezone
	I3 Change Keyboard Layout
	I4 Change WLAN Country

5 Interfacing Options
	P2 SSH Enable/Disable remote command line access to your Pi using SSH
		- Would you like the SSH server to be enabled?
		- Choose <Yes>

7 Advanced Options
	A1 Expand Filesystem
	A3 Memory Split
		- I choose 64 MB because I configure the HDMI monitor in portrait mode
		  (portrait mode requires more memory than landscape mode). If you aren't
		  changing the display rotation you can choose the lowest setting - 16 MB

Select 'Finish' to complete the configuration process, and reboot the Pi
```
<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="2%">
<b>Note: you <i>must</i> enable Predictable Network Interface Names</b>. If you don't, the network interface names may change depending on the order in which they are detected during boot, and their names may change when they are moved to non-root network namespaces. This will cause the Network Performance Monitor system to fail. Enabling Predictable Interface Names ensures that the interface names remain consistent across reboots and across network namespaces.

<br>
<br>

After rebooting, update Raspberry Pi OS:
```
sudo apt update
sudo apt upgrade
```
### Fix 'ping' command permissions

In the latest Raspberry Pi OS release the `ping` command cannot be run by the `pi` user. This prevents the network test script from running properly. To fix this, run the following command:

`sudo chmod u+s /usr/bin/ping`

The `pi` user can now ping hosts without having to use the `sudo` command.

### Install `git`
We'll use `git` to download the project files from the repository:

`sudo apt install -y git`

<hr>

[<b>Proceed to the next step: Prepare a USB flash drive</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Prepare-a-USB-flash-drive)