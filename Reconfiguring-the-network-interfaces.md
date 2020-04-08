You may need to reconfigure the network interfaces at some point, for example if you are re-deploying the Network Performance Monitor on a different network. To reconfigure the interfaces, follow these steps:

### Disable the scheduled tasks
Logged in as the `pi` user, edit the crontab:

`crontab -e`

Comment out the various scheduled tasks; this will prevent network tests from being performed until the interfaces are reconfigured.

### Disable the auto-configuration script
The script that configures the network interfaces at boot time is run via entries in `/etc/rc.local`. Disable this script by commenting out the two following two lines in `/etc/rc.local`:

`sudo nano /etc/rc.local`

Comment out the two lines, as shown here:

```
#/usr/bin/python /opt/netperf/configure_interfaces.py
#/sbin/runuser -l pi -c 'python /opt/netperf/netperf_db.py'
```
Now reboot the RPi. It will boot normally, and will request a DHCP address on the integrated Ethernet interface. You should then be able to `ssh` to the RPi on that address. Alternatively, you can log in via the console.

### Run the setup_interfaces.sh script
Run the interface setup script, it will step you through configuring each interface (same procedure as during the system installation):

`sudo /opt/netperf/setup_interfaces.py`

### Enable the auto-configuration script
Edit `/etc/rc.local` once again:

`sudo nano /etc/rc.local`

Un-comment the two lines as show below:

`sudo nano /etc/rc.local`

Comment out the two lines, as shown here:

```
/usr/bin/python /opt/netperf/configure_interfaces.py
/sbin/runuser -l pi -c 'python /opt/netperf/netperf_db.py'
```

Now reboot the RPi; the auto-configuration script will run at boot time, and the interfaces will be configured with the new information provided via `setup_interfaces.sh`

### Enable the scheduled tasks
Logged in as the `pi` user, edit the crontab:

`crontab -e`

Un-comment the various scheduled tasks; this will make them active in the crontab. The schedules will take effect as soon as you save the file, there is no need to reboot after this step.
