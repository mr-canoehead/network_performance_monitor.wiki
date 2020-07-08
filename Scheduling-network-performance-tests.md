<div>
<p><img src="https://gist.githubusercontent.com/mr-canoehead/09fe6f467f0d080862afd8802045e302/raw/43be712d4fef3918db22225f64500251ba387ab3/warn.png" width="5%"><b> Warning:</b> Internet speed tests consume data. The more frequently you run them, the more data will be consumed on a daily basis. On my system with a slow Internet connection (25-30Mbps down, 2-3Mbps up) each tests consumes about 40MB of data. Faster Internet connections will consume more data. If you have a data cap on your Internet service, be aware that these tests can add up over time. You can reduce data consumption by reducing the frequency of speedtests to once per hour, or once every two hours, or just a few times per day. The daily data consumption for Internet speed tests is shown on the daily report.
</p>
<p>
<b>You are responsible for managing applications on your network that consume Internet data.
</p>
<p>
<b>The author assumes no liability for any data overage charges you may incur as a result of running this system for an extended period.</b>
</p>
</div>

<hr>

### Adding cron job entries for network performance tests
The performance tests are scheduled via jobs in the `pi` user's crontab.

Logged in as the `pi` user, edit the crontab:

`crontab -e`

Add job schedules as follows:

```
5,35 * * * * python3 /opt/netperf/test_network.py isp > /dev/null
*/10 * * * * python3 /opt/netperf/test_network.py local > /dev/null; python3 /opt/netperf/test_network.py dns > /dev/null
* * * * * sleep 45 > /dev/null; python3 /opt/netperf/test_network.py internet_ping > /dev/null
15 0 * * * python3 /opt/netperf/prune_db.py > /dev/null
```
This schedule does the following:
- runs speedtest-cli to test Internet speed twice per hour, at 5 and 35 minutes past the hour
- runs local network performance tests (iperf3, name resolution) every 10 minutes
- tests Internet connectivity by pinging Google's nameserver once per minute
- prunes the database at 15 minutes past midnight daily. Database rows older than 7 days are deleted, and the database is compacted to recover freed space

The crontab changes take effect the moment you save it, you do not need to reboot to start the tests.

Allow the system to run for a couple of hours to collect some data before generating your first report. To verify that the tests are being executed, you can periodically run the `/opt/netperf/tools/db_rowcounts.sh` tool to view the number of rows in the various tables. The row counts should increase according to the job schedule you created.

You can view network performance graphs using the [Dashboard web page](https://github.com/mr-canoehead/network_performance_monitor/wiki/Dashboard-web-page), the graphs on the web page update automatically whenever network tests are performed.

<hr>

[<b>Proceed to the next step: Generating daily reports</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Generating-daily-reports)

