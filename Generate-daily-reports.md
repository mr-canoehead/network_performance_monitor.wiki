The report generation script is intended to be scheduled via a cron job that runs once per day. It produces a report for the previous day's performance data and outputs a PDF in the following directory:

`/mnt/usb_storage/netperf/<client_id>/reports`

On my test system, the directory is:

`/mnt/usb_storage/netperf/f216f253/reports`

where `<client_id>` is a checksum of `/etc/machine-id`. The name of the report will be in the form:

`netperf_<YYYYMMDD>.pdf`

e.g.:

`netperf_20200326.pdf`

To schedule report generation, add a cron job; as the 'pi' user run the following command:

`crontab -e`

Add a new job:

`0 1 * * * python3 /opt/netperf/netperf_report.py > /dev/null`

This will schedule a report to be generated for the previous day's data. The report will be generated at 1am daily.

The report generation script can also be run manually to either generate a report for a specified day in the past week, or for the current date. When run for the current date the report will show all accumulated data up to the time the report is run.

To run the report manually, supply the desired date as an argument:

`/opt/netperf/netperf_report.py <YYYY-MM-DD>`

e.g.:

`/opt/netperf/netperf_report.py 2020-04-06`

To run a report for the current date, you can use the command line parameter `today` e.g.:

`/opt/netperf/netperf_report.py today`

The reports can be viewed via the Reports tab on the dashboard web page.

<hr>

<p align="center">
<b>This concludes the setup procedure for the Network Performance Monitor.</b>
</p>