## Introduction
The project uses a number of scheduled tasks to execute performance tests and other activities such as report generation and database cleanup. These schedules are controlled using `systemd` timers and corresponding unit files.

The timer and unit files are located in:

`/opt/netperf/config/systemd/tasks`

During the installation process links are automatically created from these files to the `netperf` user home directory:

`/home/netperf/.config/systemd/user`

Each timer file defines a schedule and triggers a corresponding service unit file. For example the Internet speed test schedule is defined in `netperf-test-isp.timer` which triggers the unit file `netperf-test-isp.service` to execute the tests.

## Modifying a task schedule
To modify a task schedule we must modify the appropriate timer definition. The Internet speed test timer file `/opt/netperf/config/systemd/tasks/netperf-test-isp.timer` contains the following `OnCalendar` entry which controls when the tests will run:

`OnCalendar=*-*-* *:5,35:00`

This schedule will trigger the Internet speed test unit file at 5 and 35 minutes past each hour.

If we wish to run the Internet speed test task only once per hour in order to reduce data usage we can modify the OnCalendar setting as follows:

`OnCalendar=*-*-* *:5`

This revised schedule will run the Internet speed test task once per hour at 5 minutes past each hour.

When modifying a task schedule you should use the `systemd-analyze calendar` command to show how your modified task schedule will trigger the associated task. For example:

`systemd-analyze calendar --iterations=5 "*-*-* *:5"` shows the next 5 events for this calendar definition:

```
    Next elapse: Sat 2022-05-14 14:05:00 PDT
       (in UTC): Sat 2022-05-14 21:05:00 UTC
       From now: 17min left
       Iter. #2: Sat 2022-05-14 15:05:00 PDT
       (in UTC): Sat 2022-05-14 22:05:00 UTC
       From now: 1h 17min left
       Iter. #3: Sat 2022-05-14 16:05:00 PDT
       (in UTC): Sat 2022-05-14 23:05:00 UTC
       From now: 2h 17min left
       Iter. #4: Sat 2022-05-14 17:05:00 PDT
       (in UTC): Sun 2022-05-15 00:05:00 UTC
       From now: 3h 17min left
       Iter. #5: Sat 2022-05-14 18:05:00 PDT
       (in UTC): Sun 2022-05-15 01:05:00 UTC
       From now: 4h 17min left
```

After modifying the calendar event for a scheduled task we must reload the timer in order to apply the change. A script is included with the project for accomplishing this:

`sudo /opt/netperf/tools/netperf_tasks.sh reload`

The scheduled task will now run according to the revised calendar.

For more information regarding `systemd` calendar events refer to the `systemd.time` man page:

https://manpages.debian.org/testing/systemd/systemd.time.7.en.html

