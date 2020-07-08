### Adding rc.local entries
We'll use `/etc/rc.local` to automatically run the interface configuration script and start the database daemon on boot. Edit the file:

`sudo nano /etc/rc.local`

Add the following lines, right above `exit 0`

```
/opt/netperf/tools/fix_log.sh
/usr/bin/python3 /opt/netperf/configure_interfaces.py
/sbin/runuser -l pi -c 'python3 /opt/netperf/netperf_db.py &'
```
Now reboot the system:

`sudo reboot`

In a few moments the Pi will reboot. 

### Installing the bandwidth monitoring Ethernet bridge
Now is the time to insert the bandwidth monitoring bridge between your router and ISP modem:
- unplug the Ethernet cable from the WAN port of your router, and plug it into the ISP Modem network adapter of the Ethernet bridge
- plug another Ethernet cable into the WAN port of your router, and plug the other end into the Router WAN network adapter of the Ethernet bridge

In a few seconds the two LEDs on the Ethernet bridge adapters will start blinking in unison. This means that Internet traffic can now flow through the bridge.

### Verifying network connectivity

Check that the bridge is passing Internet traffic; using a device connected to your network (PC, tablet etc.) visit a couple of different websites, try playing a YouTube video, or try any other Internet related tasks you might typically do. These Internet services should respond normally.

Now ping the testing interfaces using their IP addresses from the interface configuration table you prepared earlier. You should be able to ping all interfaces except for the Ethernet bridge adapters (they don't have any Layer 3 configuration).

You can now `ssh` to the Pi using one of the configured IP addresses.

### Verifying database activity

Since the interface configuration script starts the bandwidth monitor daemon, bandwidth readings should now be flowing into the database. To confirm this, run the following command; it lists table names and row counts, updating once per second:

`watch -n 1 /opt/netperf/tools/db_rowcounts.sh`

The bandwidth table count should increase by 1 count per second (the count shown on the screen may skip numbers due to a difference between the `watch` command interval and the database update interval).

You can also run the `bridge_watcher` script to view rx/tx Mbps values for the Ethernet bridge:

`/opt/netperf/tools/bridge_watcher.sh`

<hr>

[<b>Proceed to the next step: Scheduling network performance tests</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Scheduling-network-performance-tests)