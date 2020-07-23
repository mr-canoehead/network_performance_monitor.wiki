Note: CentOS support is currently under development/testing, this page is intended for the project team only.

The main Wiki will be updated with unified instructions when the CentOS branch is merged.

#### CentOS installation

Choose a Minimal install (not Server) with no additional options selected.

#### Update the OS

`sudo dnf check-update`

`sudo dnf update -y`

#### Add the 'pi' user
For compatibility reasons we need to add the `pi` user which doesn't exist in CentOS installations:

`sudo adduser pi`

`passwd pi`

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