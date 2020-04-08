Install `git`, it will be used to clone the project repository:

`sudo apt install -y git`

Clone the repository to download the project files:

`git clone https://github.com/mr-canoehead/network_performance_monitor.git`

Run the package installer script; it will install the required applications and Python packages for this project:

`sudo network_performance_monitor/install_packages.sh`

Copy the project files to `/opt/netperf`:

`sudo cp -R network_performance_monitor/netperf /opt/netperf`

<hr>

[<b>Proceed to the next step: Identifying network interfaces etc.</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Identifying-network-interfaces-and-gathering-configuration-info)



