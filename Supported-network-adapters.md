The following is a list of network adapters that have been tested successfully with this project.

These adapters support the command used to assign an interface to a Network Namespace.
#### Known to work with this project:
<table>
  <tr>
    <th>Brand</th>
    <th>Type</th>
    <th>Model</th>
    <th>Revision</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>Panda Wireless</td>
    <td>USB 3.0 to 2.4GHz/5GHz wireless AC1200</td>
    <td>PAU0D</td>
    <td></td>
    <td>1</td>
  </tr>
  <tr>
  <tr>
    <td>Panda Wireless</td>
    <td>USB 2.0 to 2.4GHz/5GHz wireless</td>
    <td>PAU09 N600</td>
    <td></td>
    <td>1</td>
  </tr>
  <tr>
    <td>TP-Link</td>
    <td>USB 3.0 to Gigabit Ethernet</td>
    <td>UE300(UN)</td>
    <td>3.1</td>
    <td></td>
  </tr>
  <tr>
    <td>TP-Link</td>
    <td>USB 3.0 to Gigabit Ethernet</td>
    <td>UE330(UN)</td>
    <td>2.0</td>
    <td></td>
  </tr>
  <tr>
    <td>Vantec</td>
    <td>USB 3.0 to Dual Gigabit Ethernet</td>
    <td>CB-U320GNA</td>
    <td></td>
    <td>2</td>
  </tr>
  <tr>
    <td>Anker</td>
    <td>USB 3.0 to Gigabit Ethernet Adapter</td>
    <td>AK-A7610011</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>D-Link</td>
    <td>USB 3.0 to 2.4GHz/5GHz wireless</td>
    <td>DWA-182</td>
    <td>4.02</td>
    <td>3</td>
  </tr>
</table>

1. Panda Wireless has generously provided these wireless network adapters for testing with the project.
* The Panda Wireless adapters are supported by the Linux kernel in most recent distros.
* I have tested these adapters with Rasbperry Pi OS Lite 64 bit and Debian 11 amd64.
2. According to Vantec the CB-U320GNA adapter draws a maximum current of 400mA
3. The DWA-182 is not supported by the Linux kernel and there is currently no official driver for it. To use this adapter you must compile an open source driver. For instructions refer to the page [Build a driver for the D-Link DWA-182 dual band WiFi adapter](https://github.com/mr-canoehead/network_performance_monitor/wiki/Build-a-driver-for-the-D-Link-DWA-182-dual-band-WiFi-adapter).

#### <img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="3%"> Avoid the following network adapters:
<table>
  <tr>
    <th>Brand</th>
    <th>Type</th>
    <th>Model</th>
    <th>Revision</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>StarTech</td>
    <td>USB 3.0 to Dual Gigabit Ethernet Adapter with USB Port</td>
    <td>USB32000SPT</td>
    <td></td>
    <td>1</td>
  </tr>
</table>

1) When testing the StarTech USB32000SPT I experienced slow transfer speeds (half of expected) and high packet loss, particularly when performing iperf3 tests between the two interfaces on this adapter. When configured as a transparent Ethernet bridge it caused intermittent loss of Internet connectivity.

## Verifying support for Network Namespaces
For Ethernet interfaces I haven't found a way to determine if they (or rather their Linux drivers) support network namespaces. However, it seems that most Ethernet adapters do support the command used to switch network namespaces. The interface configuration script `/opt/netperf/configure_interfaces.py` that runs at boot time will print an error message if it fails to move the interface to its assigned network namespace.

For wireless network interfaces like the integrated WiFi adapter on the RPi we can use the following commands to verify support for network namespaces:

First, list the wireless interfaces - this gives us the physical name of each interface:

`iw dev`

e.g. the integrated WiFi interface on my RPi 3B+ has the physical name `phy0`

Then use the `iw phy` command to list the properties of the wireless interface:

`iw phy phy0 info`

The output of this command includes the interface's capabilities. Look for the following in the output:
```
Supported commands:
...
* set_wiphy_netns
...
```
If `set_wiphy_netns` is listed, the adapter's driver supports switching network namespaces. If it doesn't appear, the driver doesn't support the command and the interface will be left in the default (root) network namespace.

