### Configure the data storage directory
The project includes a setup script which configures the data storage directory and the data usage quota, and then steps through the interface configuration process. To run it, use the command:

`sudo /opt/netperf/setup.sh`

Choose the data storage directory you configured earlier, e.g.:

`/mnt/usb_storage/netperf`

### Configure the data usage quota
The script will prompt you to configure a data usage quota. If you have a metered Internet connection, i.e. you do not have unlimited data on your Internet service plan, you may wish to configure a data usage quota. This will prevent excessive data usage in situations where the Network Performance Monitor is allowed to run for an extended period of time.

With a data usage quota configured, the system will stop performing Internet speed tests when the data usage quota is reached. It will resume running these tests when the data usage quota is reset. Refer to the page [Managing the data usage quota](https://github.com/mr-canoehead/network_performance_monitor/wiki/Managing-the-data-usage-quota) for more information.

### Configure the web server port
The script will prompt you to choose a port for the NGINX web server to listen on. Most users should select port 80, the standard web server port.

If you intend to run other HTTP services on your Raspberry Pi you can choose a different port so that NGINX does not conflict with those services. This will affect how you access the dashboard web page; for example if you choose the alternate port 8080, you will access the dashboard web page via the following URL:

`http://<server_ip>:8080`

where `<server_ip>` is the ip address of the network interface configured in the root network namespace.

### Configure the network interfaces
The setup script will now step you through the interface selection and setup process. Use the information from your interface info table to populate the various input boxes when prompted.

The interface setup script will create network namespaces IDs with the name `ns_<interface_name>` for each non-bridge interface, so for example the network interface `wlan0` will be assigned to the network namespace `ns_wlan0`. Interfaces that don't support network namespaces will be left in the root network namespace; the interface setup script will inform you of this. In my case, the external USB 3 Dual band adapter named `wlxf48ceb9b7044` does not, so it is left in the root network namespace.

Add these names to the table. I add the name 'root' for interfaces that are left in the root network namespace. Note: the bandwidth monitoring interfaces will not have IP addresses or aliases, and they are always assigned to the `bwmonitor` network namespace.

Here is my completed table after this step:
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
    <td>root</td>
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

The script will prompt you to select SSIDs and to enter passphrases for your wireless network interfaces, so have those ready. When complete, it outputs the interface configuration file:

`/opt/netperf/config/interfaces.json`

This configuration file is used by the interface configuration script that runs at boot time.

If at some point you need to reconfigure the network interfaces, for example when moving the system to another network, please refer to the Wiki page [Reconfiguring the network interfaces](https://github.com/mr-canoehead/network_performance_monitor/wiki/Reconfiguring-the-network-interfaces).

<hr>

[<b>Proceed to the next step: Commissioning the system</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Commissioning-the-system:-adding-rc.local-entries,-installing-the-bandwidth-monitoring-bridge,-etc.)
