With your configuration info table complete, you can now run the script that generates the interface configuration JSON file:

`sudo /opt/netperf/setup_interfaces.sh`

The script will step you through the interface selection and setup process. Use the info from your table to populate the various input boxes when prompted.

The script will prompt you to select SSIDs and to enter passphrases for your wireless network interfaces, so have those ready. When complete, it outputs the interface configuration file:

`/opt/netperf/config/interfaces.json`

This configuration file is used by the interface configuration script that runs at boot time.

If at some point you need to reconfigure the network interfaces, for example when moving the system to another network, please refer to the Wiki page [Reconfiguring the network interfaces](https://github.com/mr-canoehead/network_performance_monitor/wiki/Reconfiguring-the-network-interfaces).

<hr>

[<b>Proceed to the next step: Commissioning the system</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Commissioning-the-system:-adding-rc.local-entries,-installing-the-bandwidth-monitoring-bridge,-etc.)