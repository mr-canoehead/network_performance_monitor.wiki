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

## Scheduled tasks for network performance tests etc.

The performance tests (and other tasks) are scheduled via `systemd` timers and corresponding unit files. The timers are run using the `netperf` user account which was created automatically by the project setup script.

A script for managing the scheduled tasks is included with the project:

`/opt/netperf/tools/netperf_tasks.sh`

### Install task timers

To install the scheduled task timers use the command:

`sudo /opt/netperf/tools/netperf_tasks.sh install`

### Start task timers

To begin running the tasks according to their timer schedules, use the command:

`sudo /opt/netperf/tools/netperf_tasks.sh start`

The default timers run their corresponding tasks per the following schedule:

- test Internet speed twice per hour, at 5 and 35 minutes past the hour
- run local network performance tests (iperf3, name resolution) every 10 minutes
- test DNS name resolution every 10 minutes
- test Internet connectivity by pinging Google's nameserver once per minute
- generate the daily report at 25 minutes past midnight daily
- prune the database at 15 minutes past midnight daily. Database rows older than 7 days are deleted, and the database is compacted to recover freed space

Allow the system to run for a couple of hours to collect some data before generating your first report. To verify that the tests are being executed, you can periodically run the `/opt/netperf/tools/db_rowcounts.sh` tool to view the number of rows in the various tables. The row counts should increase according to the job schedule you created.

### Modifying task schedules

You may wish to adjust the default task schedules, this can be done by modifying the `.timer` file for the associated task. Refer to the page [Modifying task schedules](https://github.com/mr-canoehead/network_performance_monitor/wiki/Modifying-task-schedules) for further information.

You can view network performance graphs using the [Dashboard web page](https://github.com/mr-canoehead/network_performance_monitor/wiki/Dashboard-web-page), the graphs on the web page update automatically whenever network tests are performed.

<hr>

[<b>Proceed to the next step: Generate daily reports</b>](https://github.com/mr-canoehead/network_performance_monitor/wiki/Generate-daily-reports)

