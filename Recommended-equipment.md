### System server
I highly recommend using a Raspberry Pi 4B for this project. The RPi 4B has high speed USB 3 ports, and it does not have the design issues that limit the speed of network interfaces as with the RPi 3B+.

The RPi 4B has only 2 high speed USB 3 ports which is not enough to support the three external network adapters typically used with this project. I recommend that you purchase a high speed USB 3 hub and connect it to one of the USB 3 ports on the Pi. A RPi 4B with a USB 3 hub will provide the fast speeds needed to drive the gigabit Ethernet bridge adapters and an external USB 3 Dual band WiFi adapter.
 
### Network adapters
<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="3%"><i> Note: if you identify USB 3 Ethernet or USB 3 Dual Band WiFi network adapters that work well with this project, please update the project team by submitting an issue with the 'network adapter info' label, and include the make, model number and (if possible) the version number of the adapter. I will add this info to the [Supported network adapters](https://github.com/mr-canoehead/network_performance_monitor/wiki/Supported-network-adapters) page of the Wiki.</i>

While the system could be run with 3 network adapters (2 x Ethernet for the bandwidth monitoring bridge, 1 x Ethernet for test execution), I suggest using 5 as with my configuration:

- 2 x Gigabit Ethernet adapters for the Bandwidth Monitor bridge
- 1 x Gigabit Ethernet adapter for the test execution network namespace
- 1 x Wireless network adapter for testing 2.4GHz wireless networks
- 1 x Dual Band Wireless adapter for testing 5GHz wireless networks

In my case I'm using the integrated Ethernet interface on the RPi 3B+ for the test execution network namespace, and the integrated wireless interface for a 2.4GHz test target.

### A note about Network Namespaces and Dual Band Wireless adapters

This project makes use of Network Namespaces, a lightweight resource isolation mechanism provided by the Linux kernel. The system creates network namespaces and moves the network adapters into those network namespaces. This achieves the interface isolation required for the project. It seems that many Dual band Wireless network adapters do not support the command used to move the interface out of the root network namespace and into its own network namespace. This means that the Dual band wireless adapter must be left in the root network namespace. This is still a valid configuration for this project, provided that all other interfaces can be moved to their own network namespaces.

The project team is working on building a list of adapters that do support Network Namespaces, we'll be adding that information to the Wiki. The RPi 4B has an integrated Dual band wireless adapter. I have not tested a RPi 4B with this project since I don't own one yet, but I have been told that the integrated wireless adapter does support Network Namespaces.

## External storage
On a Raspberry Pi it is critical to use external storage for the SQLite3 database. The Network Performance Monitor performs tens of thousands of database write operations per day. If the database is stored on the SD card it will reduce the lifespan of the card; SD cards are not designed to support so many write operations on a system that will be running 24/7. I use a 64GB USB 3 flash drive. A USB 3 SSD would be the best solution for external storage.

## Operating system
The project has been designed, built, and tested using Raspbian (the Raspberry Pi port of Debian). While it is likely possible to run this project on other Debian-derived operating systems, currently the only supported OS is Raspbian.

<hr>

[<b>Proceed to the next step: Initial Raspbian setup</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Initial-Raspbian-setup)











