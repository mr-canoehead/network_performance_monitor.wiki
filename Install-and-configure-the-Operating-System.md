Note: for CentOS 8 installations please refer to the page [Install and configure CentOS](https://github.com/mr-canoehead/network_performance_monitor/wiki/Install-and-configure-CentOS)

## Download and install Raspberry Pi OS

The project has been tested with <b>Raspberry Pi OS (32-bit) Lite 2020-05-27</b>. Download the official Raspberry Pi OS Lite image:
https://www.raspberrypi.org/downloads/raspberry-pi-os/

<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="2%"><b> Note: do not use the Desktop version of Raspberry Pi OS</b>; it has many 'tweaks' that may make it incompatible with this project. Since this project is intended to be run 'headless', a desktop environment is not needed.

### Prepare the SD card
Write the Raspberry Pi OS image to the SD card using your preferred tool. I recommend using the Raspberry Pi Imager: 

https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/

## Initial setup
After inserting the SD card in the Raspberry Pi, apply power and boot to the console. The login name is `pi` and the default password is `raspberry`

Run the Raspberry Pi OS configuration tool:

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
### Install `git`
We'll use `git` to download the project files from the repository:

`sudo apt install -y git`

<hr>




#### Clone the CentOS branch

`sudo dnf install -y git`

`git clone -b centos https://github.com/mr-canoehead/network_performance_monitor.git`

#### Copy the project files
This must be done before running the package installer script which references `/opt/netperf/scriptutils.sh`:

`sudo cp -R network_performance_monitor/netperf /opt/netperf`

#### Install the required packages

`sudo network_performance_monitor/install_packages.sh`

#### Create the data directory

Since we're installing on a PC there is no SD card to worry about, so you can put the data directory in a location of your choosing. I use `/data/netperf`:

`sudo mkdir -p /data/netperf`

`sudo chown pi:pi /data/netperf`

#### Run the setup script

`sudo /opt/netperf/setup.sh`

The interface configuration script and database daemon are now run via systemd unit files so we don't need to add anything to /etc/rc.local to commission the system. The setup script configures these unit files for us.

#### Reboot

After rebooting check that the interfaces are configured correctly in their network namespaces. You can also do the usual checks to make sure things are working, e.g.:

`/opt/netperf/tools/db_rowcounts.sh`

`/opt/netperf/tools/bridge_watcher.sh`

#### Schedule testing tasks

Edit the `pi` user's crontab and add the tasks:

`su - pi`

`crontab -e`

```
5,35 * * * * python3 /opt/netperf/test_network.py isp > /dev/null
*/10 * * * * python3 /opt/netperf/test_network.py local > /dev/null; python3 /opt/netperf/test_network.py dns > /dev/null
* * * * * sleep 45 > /dev/null; python3 /opt/netperf/test_network.py internet_ping > /dev/null
15 0 * * * python3 /opt/netperf/prune_db.py > /dev/null
0 1 * * * python3 /opt/netperf/netperf_report.py > /dev/null
``` 

Data will start being generated according to the test schedules, you can view the data via the dashboard web page. The web page can be accessed via the IP address of the interface configured in the root network namespace, e.g. on my system I access it via `http://10.1.2.150`