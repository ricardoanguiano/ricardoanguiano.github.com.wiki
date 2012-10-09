From [Ubuntu Time](https://help.ubuntu.com/community/UbuntuTime):

# Multiple Boot Systems Time Conflicts

Most operating systems (Linux/Unix/Mac) store the time on the hardware clock as UTC by default, though some systems (notably Microsoft Windows) store the time on the hardware clock as the _local_ time. This causes problems in a dual boot system if both systems view the hardware clock differently. **Changing Linux to use local time is easier and more reliable than changing Windows to use UTC, so dual-boot Linux/Windows systems tend to use local time.**

# Make Linux use 'Local' time

To tell your Ubuntu system that the hardware clock is set to _local_ time, edit `/etc/default/rcS` and change `UTC=yes` to `UTC=no`:

    --- rcS.old     2012-10-09 08:20:45.273820863 -0700
    +++ rcS 2012-10-09 08:20:55.593802352 -0700
    @@ -10,6 +10,6 @@
     TMPTIME=0
     SULOGIN=no
     DELAYLOGIN=no
    -UTC=yes
    +UTC=no
     VERBOSE=no
     FSCKFIX=no
