## Identifying your network adapters

When many network adapters are connected to the same machine, it quickly becomes confusing as to which physical network adapter corresponds to which interface name listed by the operating system. There are commands that can be used to flash the LED on an adapter in order to identify it, but not all adapters support this feature (none of mine do).

To alleviate this problem, I suggest following the procedure described below. While it may seem tedious, it will pay dividends later as you configure the system.

I physically label my external network adapters with their interface name (e.g. wlxf48ceb9b7044) using a piece of masking tape and a pen. The bandwidth monitoring bridge adapters also get labeled with “ISP LAN” and “Router WAN” respectively, as mixing these up will result in the Upload/Download speeds being reversed on the daily report.

## Step 1
Make a table listing the following:
- name of the adapter (as assigned by the operating system)
- a physical description of the adapter
- its intended purpose
- IPv4 address
- alias (a friendly name we’ll give it to make reading the daily report easier)
- network namespace

## Step 2
I start with only the integrated adapters that are built into the Raspberry Pi; all the external adapters are unplugged. I run the following command:

`ip link show`

This lists the two built-in adapters (plus the loopback adapter `lo` which we'll ignore throughout this procedure):
```
enxb827eb16f253
wlan0
```
The first is the integrated Ethernet adapter, the second is the integrated wireless network adapter. I’ll be using the integrated Ethernet adapter as the test execution interface, and the integrated wireless adapter as the 2.4 GHz wireless network testing target. I'll add them to my table:

<table>
  <tr>
    <th>Interface Name</th>
    <th>Description</th>
    <th>Purpose</th>
    <th>IPv4 Address</th>
    <th>Alias</th>
    <th>Network Namespace</th>
  </tr>
  <tr>
    <td>enxb827eb16f253</td>
    <td>Integrated Ethernet</td>
    <td>Test execution interface</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>wlan0</td>
    <td>Integrated wireless</td>
    <td>2.4 GHz wireless testing target</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

## Step 3
Now I plug in the first external network adapter - in my case, a TP-Link Gigabit Ethernet adapter. This adapter will be used for the ISP Modem side of the bandwidth monitoring Ethernet bridge. Running `ip link show` again shows a new interface:

`enxd03745448f0c`

Then the second TP-Link adapter that I'll use for the Network Router WAN side of the bandwidth monitoring Ethernet bridge:

`enxd0374550b94b`

And finally, I plug in the D-Link dual band adapter that I’ll use as the 5 GHz wireless testing target:

`wlxf48ceb9b7044`

Now, have a set of static IPv4 addresses for your subnet ready; these will be assigned to the non-bridge interfaces. Make sure that these IP addresses are not already in use, and that they won’t be assigned to other devices by your router via DHCP. Add these to the table, along with aliases (‘friendly names’) for the non-bridge interfaces. The aliases will be used on the daily report, making it easier to interpret.

The system will create network namespaces with the name `ns_<interface_name>` for each non-bridge interface, so for example the network interface `wlan0` will be assigned to the network namespace `ns_wlan0`. Add these names to the table. Note: the bandwidth monitoring interfaces will not have IP addresses or aliases, and they are always assigned to the `bwmonitor` network namespace.

Here is my completed table at the end of this procedure:
<table>
  <tr>
    <th>Interface Name</th>
    <th>Description</th>
    <th>Purpose</th>
    <th>IPv4 Address</th>
    <th>Alias</th>
    <th>Network Namespace</th>
  </tr>
  <tr>
    <td>enxb827eb16f253</td>
    <td>Integrated Ethernet</td>
    <td>Test execution interface</td>
    <td>10.1.2.100</td>
    <td>if_lan</td>
    <td>ns_enxb827eb16f253</td>
  </tr>
  <tr>
    <td>wlan0</td>
    <td>Integrated wireless</td>
    <td>2.4 GHz wireless testing target</td>
    <td>10.1.2.101</td>
    <td>if_2.4GHz</td>
    <td>ns_wlan0</td>
  </tr>
  <tr>
    <td>wlxf48ceb9b7044</td>
    <td>D-Link wireless</td>
    <td>5GHz wireless target</td>
    <td>10.1.2.102</td>
    <td>if_5GHz</td>
    <td>ns_wlxf48ceb9b7044</td>
  </tr>
  <tr>
    <td>enxd03745448f0c</td>
    <td>TP-Link Ethernet</td>
    <td>Bandwidth monitoring bridge<p>(ISP Modem LAN port)</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>bwmonitor</td>
  </tr>
  <tr>
    <td>enxd0374550b94b</td>
    <td>TP-Link Ethernet</td>
    <td>Bandwidth monitoring bridge<p>(Router WAN port)</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>bwmonitor</td>
  </tr>
</table>

<img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="5%"><b> Note: The IP addresses shown in this table are provided as an example. The addresses you assign to your network interfaces and the address of the d|Interface Name|Description|Purpose|IPv4 Address|Alias|Network Namespace|
|-|-|-|-|-|-|
|enxb827eb16f253|Integrated Ethernet|Test execution interface|10.1.2.100|if_lan|ns_enxb827eb16f253|
|wlan0|Integrated wireless|2.4 GHz wireless target|10.1.2.101|if_2.4GHz|ns_wlan0|
|wlxf48ceb9b7044|D-Link wireless|5 GHz wireless target|10.1.2.102|if_5GHz|ns_wlxf48ceb9b7044|
|enxd03745448f0c|TP-Link Ethernet|Bandwidth monitoring bridge<p>(ISP Modem LAN port)|n/a|n/a|bwmonitor|
|enxd0374550b94b|TP-Link Ethernet|Bandwidth monitoring bridge<p>(Router WAN port)|n/a|n/a|bwmonitor|
efault gateway must match your network.

<hr>

[<b>Proceed to the next step: Configuring the network interfaces</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Configuring-the-network-interfaces)