### Clone the project repository

`git clone https://github.com/mr-canoehead/network_performance_monitor.git`

### Install the project files

`sudo cp -R network_performance_monitor/netperf /opt/netperf`

### Install the required OS and Python packages

<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="2%">&nbsp;<b>Note: Ookla has changed their CLI installation links and procedure, the Ookla Speedtest CLI must be installed manually prior to running the package installation script:</b> https://github.com/mr-canoehead/network_performance_monitor/issues/30



#### Download and extract the Ookla Speedtest CLI binary:

on <b>Raspberry Pi OS (64 bit)</b> systems:
```
wget https://install.speedtest.net/app/cli/ookla-speedtest-1.1.1-linux-aarch64.tgz
tar -xvf ookla-speedtest-1.1.1-linux-aarch64.tgz
```
on <b>Raspberry Pi OS (32 bit)</b> systems:
```
wget https://install.speedtest.net/app/cli/ookla-speedtest-1.1.1-linux-armhf.tgz
tar -xvf ookla-speedtest-1.1.1-linux-armhf.tgz
```
on <b>Debian / other</b> systems:
```
wget https://install.speedtest.net/app/cli/ookla-speedtest-1.1.1-linux-x86_64.tgz
tar -xvf ookla-speedtest-1.1.1-linux-x86_64.tgz
```
#### Install Ookla Speedtest CLI binary

`sudo cp speedtest /usr/bin`

#### Accept the Ookla license agreement

Run the speedtest client in order to accept the Ookla license agreement (it will prompt you to type in 'yes'). This only needs to be done once the first time the CLI is run:

`su -c /usr/bin/speedtest pi`


now proceed with the package installer:

`sudo network_performance_monitor/install_packages.sh`

This task will take several minutes to complete.

<hr>

[<b>Proceed to the next step: Identify network interfaces etc.</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Identify-network-interfaces-and-gather-configuration-info)
