The report generation script is intended to be scheduled via a cron job that runs once per day. It produces a report for the previous day's performance data and outputs a PDF in the following directory:

`/mnt/usb_storage/netperf/<client_id>/reports`

where `<client_id>` is an id derived from the CPU serial number of the computer the system is running on (leading zeros are stripped). The name of the report will be in the form:

`<client_id>_<YYYYMMDD>_netperf.pdf`

e.g.:

`f216f253_20200326_netperf.pdf`

To schedule report generation, add a cron job; as the 'pi' user run the following command:

`crontab -e`

Add a new job:

0 1 * * * python /opt/netperf/netperf_report.py > /dev/null

This will schedule a report to be generated for the previous day's data. The report will be generated at 1am daily.

The report generation script can also be run manually to either generate a report for a specified day in the past week, or for the current date. When run for the current date the report will show all accumulated data up to the time the report is run.

To run the report manually, supply the desired date as an argument:

`/opt/netperf/netperf_report.py <YYYY-MM-DD>`

e.g.:

`/opt/netperf/netperf_report.py 2020-04-06`

To run a report for the current date, you can use the command line parameter `today` e.g.:

`/opt/netperf/netperf_report.py today`

A standardized method of distributing the report has not yet been developed, that is left up to the system implementer. One possibility is to upload the report to DropBox via a scheduled cron job. Integration between Python and DropBox is fairly straightforward.

It might be useful to implement a lightweight web server to provide local access to performance data via a web page, this may be considered as an enhancement for a future release of this project.

<hr>

<p align="center">
<b>This concludes the setup procedure for the Network Performance Monitor.</b>
</p>