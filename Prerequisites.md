## Hardware
### System server
I highly recommend using a Raspberry Pi 4B for this project. The RPi 4B has high speed USB 3 ports, and it does not have the design issues that limit the speed of network interfaces as with the RPi 3B+.

The RPi 4B has only 2 high speed USB 3 ports which is not enough to support the three external network adapters typically used with this project. I recommend that you purchase a high speed USB 3 hub and connect it to one of the USB 3 ports on the Pi. A RPi 4B with a USB 3 hub will provide the fast speeds needed to drive the gigabit Ethernet bridge adapters and an external USB 3 Dual band WiFi adapter.

Nothing precludes running this project on a conventional PC, a USB 3 hub should still be used if the PC does not have at least 3 high speed USB 3 ports.

An interesting configuration to try would be a NUC style PC with a quad-port Ethernet card and two USB 3 Dual band wireless adapters; if you do experiment with such a configuration I would be interested to hear about! We could add a page to the Wiki to document your system, I'm certain it would be of interest to others as well.

A note about running the project on a PC: you should use Debian-derived operating systems, as these would closely match the structure of Raspbian which based on Debian. The system was designed, built, and tested using Raspbian.
 
### Network adapters
While the system could be run with only 3 network adapters, I suggest using 5 as with my configuration:

- 2 x Gigabit Ethernet adapters for the Bandwidth Monitor bridge
- 1 x Gigabit Ethernet adapter for the test execution network namespace
- 1 x Wireless network adapter for testing 2.4GHz wireless networks
- 1 x Dual Band Wireless adapter for testing 5GHz wireless networks

### A note about Network Namespaces and Dual Band Wireless adapters

This project makes use of Network Namespaces, a lightweight resource isolation mechanism provided by the Linux kernel. The system creates network namespaces and moves the network adapters into those namespaces. This achieves the interface isolation required for the project. It seems that many Dual band Wireless network adapters do not support the command used to move the interface out of the root network namespace and into its own network namespace. This means that the Dual band wireless adapter must be left in the root namespace. This is still a valid configuration for this project, as long as all other interfaces can be moved to a network namespace.

The project team is working on building a list of adapters that do support Network Namespaces, we'll be adding that information to the Wiki. The RPi 4B has an integrated Dual band wireless adapter. I have not tested a RPi 4B with this project since I don't own one yet, but I have been told that the integrated wireless adapter does support Network Namespaces.
















