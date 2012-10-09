From [Ubuntu Time](https://help.ubuntu.com/community/UbuntuTime):

Changing Linux to use local time is easier and more reliable than changing Windows to use UTC, so dual-boot Linux/Windows systems tend to use local time. 

# Make Linux use 'Local' time

To tell your Ubuntu system that the hardware clock is set to 'local' time:

    1. edit /etc/default/rcS
    1. add or change the following section

    # Set UTC=yes if your hardware clock is set to UTC (GMT)
    UTC=no