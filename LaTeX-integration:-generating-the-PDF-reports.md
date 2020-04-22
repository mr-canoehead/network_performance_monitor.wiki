### Introduction
I am providing this information for the many people who have asked for details about how the system generates the daily PDF reports. Please note that I am very much a beginner with regards to LaTeX; there may be better ways to accomplish Python/LaTeX integration.

At a high level, here is what the report generation script `netperf_report.py` does when you run it:
- queries the SQLite3 database to get performance values for the reporting day
- calculates some metrics such as average upload/download speeds etc.
- averages the bandwidth usage readings into 10 minute intervals
- generates the graph image files using matplotlib
- generates a list of key-value pairs containing the values to be used for populating the report
  (e.g. paths to the graph image files to be included in the report)
- invokes `pdflatex` to compile the daily report template and generate the final PDF report file.

### Report key-values
This was the linchpin of integrating the LaTeX report with the Python application. I use the `pgfkeys` LaTeX package which provides a nice tree-like structure for storing and querying keys and their associated values.

The key-value list created by the report generation script looks like this:
```
\pgfkeyssetvalue{main/metrics/rx_mbps_avg}{29.42}
\pgfkeyssetvalue{main/speedtest_chart_name}{speedtest_chart.pdf}
\pgfkeyssetvalue{data_usage/data_usage_gb}{1.88}

etc.
```

The script writes the key-value list to a file:  `report_keyvalues.tex`. The LaTeX report includes these at compile time via the following command:

`\input{report_keyvalues.tex}`

Now the list of key-value pairs is part of the LaTeX document, and it can be queried via commands like this:

`\pgfkeysvalueof{main/metrics/rx_mbps_avg}`

This gets compiled to the value associated with the key `main/metrics/rx_mbps_avg`:

`29.42`

Note that I created a 'shorthand' command for querying the key-value list, which is why you'll see `\getval{}` used in the report template. Here is how that command was created:

`\let\getval\pgfkeysvalueof`

Now we can query the key-values like this:

`\getval{main/metrics/rx_mbps_avg}`

### LaTeX scripting

LaTeX has its own scripting language which is useful for handling variable content. I use this scripting to:

1. determine whether to include the bandwidth measurement graph if there are readings for the reporting day, or to instead display a message in the report - "There are no bandwidth readings for the reporting day"
2. iterate over the list of iperf3 test targets and create a subsection for each one with its own iperf3 performance graph and metrics.

Take a look at the report template `/opt/netperf/templates/netperf_report_template.tex` to see how this scripting is used, e.g. `\foreach \interface in \interfaces {...}`

<br>


If you have questions about the report generation process that aren't answered here, please contact the repository owner.