
### Install Debian 10
This project has been tested with Debian 10. When installing this operating system choose a Minimal install with no additional options selected; this is the configuration that was used for developing and testing Debian compatibility. Other configurations of Debian may work but they have not been verified.

### Update the OS
After the initial installation, update the operating system:

```
sudo apt update
sudo apt upgrade -y
```
### Add the 'pi' user
For compatibility reasons we need to add the `pi` user which doesn't exist on Debian installations:
```
sudo adduser pi
```
### Create the data directory

The application data directory will be used to store the database, log file, and reports. Create a directory in your preferred location; for development/testing purposes I have been using `/data/netperf`:

```
sudo mkdir -p /data/netperf
sudo chown pi:pi /data/netperf
```
### Install `git`
We'll use `git` to download the project files from the repository:

`sudo apt install -y git`

### Clone the project repository

`git clone https://github.com/mr-canoehead/network_performance_monitor.git`

<hr>

[<b>Proceed to the next step: Install project files and required software packages</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Install-project-files-and-required-software-packages)
