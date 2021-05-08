### Clone the project repository

`git clone https://github.com/mr-canoehead/network_performance_monitor.git`

### Install the project files

`sudo cp -R network_performance_monitor/netperf /opt/netperf`

### Install the required OS and Python packages

`sudo network_performance_monitor/install_packages.sh`

This task will take several minutes to complete.

<br>

<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="3%"><b>&nbsp;&nbsp;Note: the latest version of the eventlet module is incompatible with gunicorn. As a workaround, you must replace eventlet with a previous version using these steps:</b>

Uninstall eventlet 0.31.0:

`sudo pip3 uninstall eventlet`

Install eventlet 0.30.2:

`sudo pip3 install eventlet==0.30.2`


<hr>

[<b>Proceed to the next step: Identify network interfaces etc.</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Identify-network-interfaces-and-gather-configuration-info)
