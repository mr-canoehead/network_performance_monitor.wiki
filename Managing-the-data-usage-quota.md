When a data usage quota is configured, the system keeps track of a running total of the amount of data used for Internet speed testing. This can add up over time, so to prevent excessive data usage on metered Internet connections I suggest setting a data usage quota.

With a data usage quota configured, the system will stop performing Internet speed tests when the quota is reached. The system will resume Internet speed tests when you reset the running total back to zero. The current running total and data usage quota values are shown on the daily report. The system will add a warning to the report if the data usage quota has been reached.

### Configuring the data usage quota
The system setup script gives you an opportunity to configure the data usage quota. You can also manage the settings at any time using the following commands.

For example, to set the data usage quota to 10GB, I would use the command:

`sudo /opt/netperf/netperf_settings.py --set data_usage_quota_GB --value 10`

Then enable the data usage quota:

`sudo /opt/netperf/netperf_settings.py --set enforce_quota --value true`

To disable this feature and allow unlimited data usage for Internet speed tests, use the following command:

`sudo /opt/netperf/netperf_settings.py --set enforce_quota --value false`

### Resetting the running total
If you want to reset the running total of data usage back to zero, use the following command:

`/opt/netperf/reset_data_usage.py`

If the system has stopped performing Internet speed tests due to the data usage quota being reached, resetting the running total will allow the system to resume Internet speed tests. The running total will start accumulating again, starting from zero.

This command can be used to enable Internet speed tests again at the start of your Internet service billing cycle. This can be done by scheduling a cron job to run the command. 





