Raspberry Pi 1 Model B
- https://www.raspberrypi.org/products/model-b/

OS
========================================================================
     pi@raspberrypi:~ $ uname -a
     Linux raspberrypi 4.1.19+ #858 Tue Mar 15 15:52:03 GMT 2016 armv6l GNU/Linux
     pi@raspberrypi:~ $ cat /etc/issue
     Raspbian GNU/Linux 8 \n \l

Memory
========================================================================
		  total       used       free     shared    buffers     cached
     Mem:        445376      92448     352928       4536      13856      41224
     -/+ buffers/cache:      37368     408008
     Swap:       102396          0     102396


CPU
========================================================================
     pi@raspberrypi:~ $ cat /proc/cpuinfo
     processor       : 0
     model name      : ARMv6-compatible processor rev 7 (v6l)
     BogoMIPS        : 2.00
     Features        : half thumb fastmult vfp edsp java tls
     CPU implementer : 0x41
     CPU architecture: 7
     CPU variant     : 0x0
     CPU part        : 0xb76
     CPU revision    : 7

     Hardware        : BCM2708
     Revision        : 000e
     Serial          : 00000000e02f74a4


Disk
========================================================================
     root@raspberrypi:/home/pi# fdisk -l /dev/mmcblk0

     Disk /dev/mmcblk0: 7.4 GiB, 7969177600 bytes, 15564800 sectors
     Units: sectors of 1 * 512 = 512 bytes
     Sector size (logical/physical): 512 bytes / 512 bytes
     I/O size (minimum/optimal): 512 bytes / 512 bytes
     Disklabel type: dos
     Disk identifier: 0x6f92008e

     Device         Boot  Start     End Sectors  Size Id Type
     /dev/mmcblk0p1        8192  131071  122880   60M  c W95 FAT32 (LBA)
     /dev/mmcblk0p2      131072 2658303 2527232  1.2G 83 Linux
