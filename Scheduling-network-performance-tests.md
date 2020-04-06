### Adding cron job entries
The various performance tests (iperf3, speedtest-cli, etc.) are scheduled via jobs in the 'pi' user's crontab.

Logged in as the 'pi' user, edit the crontab:

`crontab -e`

Add job schedules as follows:

```
5,35 * * * * python /opt/netperf/test_network.py isp > /dev/null
*/10 * * * * python /opt/netperf/test_network.py local > /dev/null; python /opt/netperf/test_network.py dns > /dev/null
* * * * * sleep 45 > /dev/null; python /opt/netperf/test_network.py internet_ping > /dev/null
15 0 * * * python /opt/netperf/prune_db.py > /dev/null
```


