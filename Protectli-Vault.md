The [Protectli Vault](https://protectli.com/) firewall micro appliance/mini PC is an excellent platform for the Network Performance Monitor.
Protectli has generously provided a Vault FW4B in support of this project.

<img src="https://user-images.githubusercontent.com/10369989/95004489-a5d46b00-05a0-11eb-8730-d47a785da7a3.png" alt="warning" width="300px">
<br>
<br>

I have tested the project with the Vault FW4B which includes 4 gigabit Ethernet adapters and an optional 2.4GHz WiFi module. For monitoring 5GHz networks I connected a D-Link DWA-182 dual band WiFi USB adapter.

## Installation notes for the Vault 4

Install Debian 11 "bullseye" choosing a minimal install with SSH server enabled.

Install the `sudo` command (must be done as `root`):

`apt install -y sudo`

All subsequent configuration steps should be performed using a regular user account with `sudo` permission. 

Install `ethtool`, it is useful for identifying the Ethernet ports and for checking adapter driver status:

`sudo apt install -y ethtool`

### Install driver for the WiFi module
The AzureWave 2.4GHz mini PCIe WiFi card requires the `rt2800usb` driver. This driver is included in the `non-free` repository. 

To add the `non-free` repository, create a new `apt` source config file:

`sudo nano /etc/apt/sources.list.d/nonfree.list`

Add the following line:

`deb http://http.debian.net/debian/ bullseye main contrib non-free`

Download the new package info:

`sudo apt update`

Install the `firmware-misc-nonfree` package

`sudo apt install -y firmware-misc-nonfree`

Reboot the Vault. The `rt2800usb` driver should associated with the WiFi adapter. To check this, use the `ethtool` command, e.g.:

`sudo ethtool -i wlx1c4bd67dab02`

The output should include the following line:

`driver: rt2800usb`

Since my D-Link DWA-182 adapter does not have kernel support I had to build the driver from source. I followed the instructions on the page [Build a driver for the D-Link DWA-182 dual band WiFi adapter](https://github.com/mr-canoehead/network_performance_monitor/wiki/Build-a-driver-for-the-D-Link-DWA-182-dual-band-WiFi-adapter).

## Identify network interfaces

The ports on the Vault 4 are physically labeled WAN, LAN, OPT1, and OPT2. It is useful to note down which interface name corresponds to which physical port. To do this, use the `ethtool` command to flash the LED on each physical port. For example on my system the following command will flash the green LED on the WAN port for 30 seconds:

`sudo ethtool --identify enp1s0 30`

On my system the list of Ethernet interfaces is:

<table>
  <tr>
    <th>Port label</th>
    <th>Interface name</th>
    <th>Intended use</th>
  <tr>
  <tr>
    <td>WAN</td>
    <td>enp1s0</td>
    <td>n/a (not connected)</td>
  </tr>
  <tr>
    <td>LAN</td>
    <td>enp2s0</td>
    <td>Test execution interface (LAN port on router)</td>
  </tr>
  <tr>
    <td>OPT1</td>
    <td>enp3s0</td>
    <td>Bandwidth monitoring bridge - downstream (WAN port of router)</td>
  </tr>
  <tr>
    <td>OPT2</td>
    <td>enp4s0</td>
    <td>Bandwidth monitoring bridge - upstream (LAN port of ISP modem)</td>
  </tr>
</table>

## Complete the installation
Now that the initial OS configuration is complete, follow the additional steps listed on the page:
[Install and configure Debian](https://github.com/mr-canoehead/network_performance_monitor/wiki/Install-and-configure-Debian)

and then continue the installation on the page: [Install project files and required software packages](https://github.com/mr-canoehead/network_performance_monitor/wiki/Install-project-files-and-required-software-packages)
