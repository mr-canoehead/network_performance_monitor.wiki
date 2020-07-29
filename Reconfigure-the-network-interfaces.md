You may need to reconfigure the network interfaces at some point, for example if you are redeploying the Network Performance Monitor on a different network. To reconfigure the interfaces, follow these steps:

### Disable the performance tests
Logged in as the `pi` user, edit the crontab:

`crontab -e`

Comment out the various scheduled tasks; this will prevent network tests from being performed until the interfaces are reconfigured.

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

### Enable the scheduled tests
Logged in as the `pi` user, edit the crontab:

`crontab -e`

Un-comment the various scheduled tasks; this will make them active in the crontab. The schedules will take effect as soon as you save the file, there is no need to reboot after this step.
