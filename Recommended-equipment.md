<p align="center"><img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="20%"></p>

# A message from the author: The Wiki is currently being updated to reflect recent changes to the installation procedure. Please defer new installations until the edits are complete; I will remove this message after successful testing of the revised installation procedure. (07 May 2022)

### Introduction
The Network Performance Monitor is a highly configurable system. A basic configuration is a Raspberry Pi 4B with no additional external network adapters. This provides a system with the following capabilities:
- Internet speed tests
- Internet outage detection
- name resolution tests
- local network performance tests for one WiFi network (2.4GHz or 5GHz)

The Bandwidth Monitor feature can be enabled by adding two external USB 3 Gigabit Ethernet adapters. In addition to the capabilities listed above, this feature adds the ability to view bandwidth usage patterns throughout the day.

If you wish to monitor the performance of an additional WiFi network, an external USB 3 dual band WiFi adapter can be added to the system.

### System server
The Raspberry Pi 4B is a good platform for this project. If you are using USB adapters with the system I recommend connecting them to the RPi via an externally powered USB 3 hub. Note that most models of the Raspberry Pi can only supply a limited amount of power to attached USB devices (1.2A maximum in total); exceeding this limitation may cause interface instability. Using an externally powered USB 3 hub ensures that this limitation will not affect your implementation.

The [Protectli Vault 4](https://protectli.com/vault-4-port/) firewall micro appliance/mini PC is a good alternative to the RPi 4B. Protectli has generously provided a Vault FW4B in support of this project.

<img src="https://user-images.githubusercontent.com/10369989/95004489-a5d46b00-05a0-11eb-8730-d47a785da7a3.png" alt="warning" width="300px">
<br>
<br>

The Vault 4 has 4 integrated Ethernet ports and uses an mSATA SSD for storage.

For installation notes on this platform refer to the page [Protectli Vault](https://github.com/mr-canoehead/network_performance_monitor/wiki/Protectli-Vault)

The system can also be implemented using a conventional PC running CentOS, Fedora, or Debian. 

### Network adapters
<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="3%"><i> Note: if you identify USB 3 Ethernet or USB 3 Dual Band WiFi network adapters that work well with this project, please update the project team by submitting an issue with the 'network adapter info' label, and include the make, model number and (if possible) the version number of the adapter. I will add this info to the [Supported network adapters](https://github.com/mr-canoehead/network_performance_monitor/wiki/Supported-network-adapters) page of the Wiki.</i>

### A note about Network Namespaces and Dual Band Wireless adapters

This project makes use of Network Namespaces, a lightweight resource isolation mechanism provided by the Linux kernel. The system creates network namespaces and moves the network adapters into those network namespaces. This achieves the interface isolation required for the project. It seems that many Dual band Wireless network adapters do not support the command used to move the interface out of the root network namespace and into its own network namespace. This means that the Dual band wireless adapter must be left in the root network namespace. This is still a valid configuration for this project, provided that all other interfaces can be moved to their own network namespaces.

The project team is working on building a list of adapters that do support Network Namespaces, we'll be adding that information to the Wiki. The RPi 4B has an integrated Dual band wireless adapter which supports Network Namespaces and works well with this project.

## External storage
On a Raspberry Pi it is critical to use external storage for the SQLite3 database. The Network Performance Monitor performs tens of thousands of database write operations per day. If the database is stored on the SD card it will reduce the lifespan of the card; SD cards are not designed to support so many write operations on a system that will be running 24/7. A USB 3 flash drive will work, I have tested the system with an ADATA 64GB flash drive. A USB 3 SSD would be the best solution for external storage.

I am currently testing a [Western Digital SN550 250GB NVMe SSD](https://www.westerndigital.com/products/internal-drives/wd-blue-nvme-ssd) using a [Plugable NVMe USB 3.1 enclosure](https://plugable.com/products/usbc-nvme/), this seems to be a good solution for external storage. I configured the Pi to boot from the NVMe drive by following [this tutorial](https://www.tomshardware.com/news/boot-raspberry-pi-from-usb,39782.html).

## Operating system
The project has been tested with the following operating systems:
 - Raspberry Pi OS Lite
 - CentOS 8
 - Fedora 32
 - Debian 10

<hr>

[<b>Proceed to the next step: Install the operating system</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Install-the-operating-system)











