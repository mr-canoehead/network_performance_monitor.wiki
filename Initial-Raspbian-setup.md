## Download and install Raspbian

The project has been tested with <b>Raspbian Buster Lite 2020-02-13</b>. Download the official Raspbian Buster Lite image:
https://www.raspberrypi.org/downloads/raspbian/

<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="5%"><b> Note: do not use the Desktop version of Raspbian</b>; it has many 'tweaks' that may make it incompatible with this project. Since this project is intended to be run 'headless', a desktop environment is not needed.

### Prepare the SD card
Prepare the SD card by using your preferred tool to write the .img file to the card. I use the `dd` utility to accomplish this task, for example:

`sudo dd bs=4M if=2020-02-13-raspbian-buster-lite.img of=/dev/mmcblk0 status=progress`

Note: exercise extreme caution if you use `dd`; people call it 'disk-destroyer' with good reason! If you give it the wrong target, it will happily overwrite data on whatever device you accidentally tell it to.

## Initial setup
After inserting the SD card in the Raspberry Pi, apply power and boot to the console. The login name is `pi` and the default password is `raspberry`

Run the Raspbian configuration tool:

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
	I4 Change Wi-Fi Country
		(Not strictly necessary since we're not configuring the Pi as an access point, but it does get rid of the 'rfkill' warning)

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
<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="5%">
<b>Note: you <i>must</i> enable Predictable Network Interface Names</b>. If you don't, the network interface names may change depending on the order in which they are detected during boot, and their names may change when they are moved to non-root network namespaces. This will cause the Network Performance Monitor system to fail. Enabling Predictable Interface Names ensures that the interface names remain consistent across reboots and across network namespaces.

<br>
<br>

After rebooting, update Raspbian:
```
sudo apt update
sudo apt upgrade
```
<hr>

[<b>Proceed to the next step: Preparing a USB flash drive</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Preparing-a-USB-flash-drive)




