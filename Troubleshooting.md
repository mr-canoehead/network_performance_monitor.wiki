## Application log
The Network Performance Monitor produces a log file containing messages from the various processes it is comprised of. These processes all write to the same log file, each entry is identified with the source process:
<table>
    <tr>
        <th>process description</th>
        <th>log file identification string</th>
    </tr>
    <tr>
        <td>database daemon</td>
        <td>netperf_db</td>
    </tr>
    <tr>
        <td>bandwidth monitor daemon</td>
        <td>bwmonitor</td>
    </tr>
    <tr>
    </tr>
        <td>interface configuration script</td>
        <td>configure_interfaces</td>
    <tr>
        <td>network testing process</td>
        <td>test_network</td>
    </tr>
    <tr>
        <td>report generation script</td>
        <td>daily report</td>
    </tr>
</table>

In a typical installation the application log file can be found at the following path:

`/mnt/usb_storage/netperf/log/netperf.log`

You can watch for messages as they are written to the file by 'tailing' it, e.g.:

`tail -f /mnt/usb_storage/netperf/log/netperf.log`

### Log level

The log level used by the various processes is set by an entry in the system configuration file `/opt/netperf/config/netperf.json`, the default level is `INFO`.

You can increase the log level by changing this setting, for example: to use the highest level of logging, change the setting to `DEBUG`:

`sudo /opt/netperf/netperf_settings.py --set log_level --value DEBUG` 

This will change the log_level setting in the application config file. While you can edit the file directly, this method is safer; it prevents formatting errors from being introduced into the configuration file.

Some process, such as test_network.py, will pick up this change the next time they are run via the crontab. Other process, including the bandwidth monitoring daemon and the database daemon, need to be restarted to pick up the change. The easiest way to restart these processes is to reboot the Network Performance Monitor server.

## Database table row counts

The system includes a tool which queries the database and lists the row counts of each table. You can run this tool using the following command:

`/opt/netperf/tools/db_rowcounts.sh`

Here is example output from this command on my test system:

```
Database file: /mnt/usb_storage/netperf/f216f253/database/f216f253.db

Table        Rowcount
-----        --------
bandwidth    20660
ping         376
iperf3       34
dns          34
speedtest    12
data_usage   12
isp_outages  0
```
This tool is useful for verifying database activity; the row counts should increase in accordance with their related job schedules in the crontab. Note that the speedtest row count will not increase if the system has reached the configured data usage quota. The data_usage row count will only increase if a speed test is run and the data usage quota is enabled.

## Bridge watcher

The system includes a tool which shows the current rx Mbps / tx Mbps for the bandwidth monitor. You can run this tool using the following command:

`/opt/netperf/tools/bridge_watcher.sh`

Here is example output from my test system:
```
Ethernet Bridge Watcher
Press Q to exit.

Database file: /mnt/usb_storage/netperf/f216f253/database/f216f253.db

rx_Mbps  tx_Mbps
-------  -------
 0.0012   0.0008
```
The tool will continue printing the rx_Mbps/tx_Mbps values until you press the 'Q' key.



