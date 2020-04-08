### Adding rc.local entries
We'll use `/etc/rc.local` to automatically run the interface configuration script and start the database daemon on boot. Edit the file:

`sudo nano /etc/rc.local`

Add the following lines, right above `exit 0`

```
/usr/bin/python /opt/netperf/configure_interfaces.py
/sbin/runuser -l pi -c 'python /opt/netperf/netperf_db.py'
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

Since the interface configuration script starts the bandwidth monitor daemon, bandwidth readings should now be flowing into the database. To confirm this, we can perform a simple query using `sqlite3`:

Note that the <client_id> value varies from one system to the next (it is based on the serial number of the Pi). Change <client_id> to match your system.

`sqlite3 /mnt/usb_storage/netperf/<client_id>/database/<client_id>.db`

On my test system the command looks like this:

`sqlite3 /mnt/usb_storage/netperf/f216f253/database/f216f253.db`

You should now see a SQLite prompt:
```
SQLite version 3.27.2 2019-02-25 16:06:06
Enter ".help" for usage hints.
sqlite>
```
Execute the following query:

`select count(*) from bandwidth;`

This counts the number of rows in the bandwidth table. Wait a few moments and run the query again; it should increment once per second.

To exit the SQLite session, press the keys `<Ctrl>+<d>`

<hr>

[Proceed to the next step: Scheduling network performance tests](https://github.com/mr-canoehead/network_performance_monitor/wiki/Scheduling-network-performance-tests)