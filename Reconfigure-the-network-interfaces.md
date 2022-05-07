You may need to reconfigure the network interfaces at some point, for example if you are redeploying the Network Performance Monitor on a different network. To reconfigure the interfaces, follow the steps listed below.
<hr>
<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="20px"><b> Note: If you are using the Bandwidth Monitor feature, while reconfiguring the interfaces
network traffic will not be passed via the Bandwidth Monitor bridge. You should connect your ISP modem directly to your router until the interface reconfiguration is complete.
<hr>

### Disable the performance tests and other scheduled tasks

To disable the scheduled tasks use the command:

`sudo /opt/netperf/tools/netperf_tasks.sh stop`

### Disable the interface configuration service
The interfaces are configured by a script run by the `netperf-interfaces` service. Disabling the service will prevent the script from running at boot time. Use the following command to disable the service:

`sudo systemctl disable netperf-interfaces`

### Reboot
Now reboot the RPi. It will boot normally, and will request a DHCP address on the integrated Ethernet interface. You should then be able to `ssh` to the RPi on that address. Alternatively, you can log in via the console.

### Run the setup_interfaces.sh script
Run the interface setup script, it will step you through configuring each interface (same procedure as during the initial system installation):

`sudo /opt/netperf/setup_interfaces.sh`

### Enable the interface configuration service
Use the following command to enable the interface configuration service:

`sudo systemctl enable netperf-interfaces`

During the next reboot the interfaces will be configured using the new configuration file.

### Reboot

Reboot the RPi again; the interfaces will be configured using the new information provided via `setup_interfaces.sh`

### Enable the scheduled tasks

To install and enable the scheduled tasks use the commands:

```
sudo /opt/netperf/tools/netperf_tasks.sh install
sudo /opt/netperf/tools/netperf_tasks.sh start
```
The scheduled tasks will start running according to their timer schedules.