### Clone the project repository

`git clone https://github.com/mr-canoehead/network_performance_monitor.git`

### Install the project files

`sudo cp -R network_performance_monitor/netperf /opt/netperf`

### Install the required OS and Python packages

<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="2%">&nbsp;<b>Note: Ookla has changed their CLI installation links and procedure, refer to the workaround in issue #30 prior to running the package installation script:</b> https://github.com/mr-canoehead/network_performance_monitor/issues/30

`sudo network_performance_monitor/install_packages.sh`

This task will take several minutes to complete.

<hr>

[<b>Proceed to the next step: Identify network interfaces etc.</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Identify-network-interfaces-and-gather-configuration-info)
