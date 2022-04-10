
### Install CentOS 8 or Fedora 32
This project has been tested with CentOS 8 and Fedora 32. When installing these operating systems choose a Minimal install with no additional options selected; this is the configuration that was used for developing and testing CentOS / Fedora compatibility. Other configurations of CentOS 8 / Fedora 32 may work, but they have not been verified.

### Update the OS
After the initial installation, update the operating system:

```
sudo dnf check-update
sudo dnf update -y
```
### Clone the project repository

`git clone https://github.com/mr-canoehead/network_performance_monitor.git`

### Add the 'pi' user
For compatibility reasons we need to add the `pi` user which doesn't exist on CentOS / Fedora installations:
```
sudo adduser pi
sudo passwd pi
```
### Create the data directory

The application data directory will be used to store the database, log file, and reports. Create a directory in your preferred location; for development/testing purposes I have been using `/data/netperf`:

```
sudo mkdir -p /data/netperf
sudo chown pi:pi /data/netperf
```
### Disable NetworkManager
To prevent NetworkManager from interfering with the interface configuration process we must disable the NetworkManager service:
```
sudo systemctl stop NetworkManager
sudo systemctl disable NetworkManager
```
This prevents the NetworkManager service from starting during the boot process.

### Configure name resolution
Add a nameserver to `/etc/resolv.conf`. The nameserver address is typically the address of your network router.

`sudo nano /etc/resolv.conf`

Add a line with the following format:

`nameserver <ip_address>`

for example, on my system the setting is:

`nameserver 10.1.2.1`

### Install `git`
We'll use `git` to download the project files from the repository:

`sudo dnf install -y git`

<hr>

[<b>Proceed to the next step: Install project files and required software packages</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Install-project-files-and-required-software-packages)


