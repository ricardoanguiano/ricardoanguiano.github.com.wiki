Pandaboard running Ubuntu 12.04 server

# OS
     ricardo@panda1204:~$ lsb_release -a
     No LSB modules are available.
     Distributor ID: Ubuntu
     Description:    Ubuntu 12.04 LTS
     Release:        12.04
     Codename:       precise

# Memory
     ricardo@panda1204:~$ free
                  total       used       free     shared    buffers     cached
     Mem:        926392     183268     743124          0      12600     127320
     -/+ buffers/cache:      43348     883044
     Swap:       524240          0     524240

# CPU
     Processor       : ARMv7 Processor rev 2 (v7l)
     processor       : 0
     BogoMIPS        : 596.46
     processor       : 1
     BogoMIPS        : 582.68
     Features        : swp half thumb fastmult vfp edsp thumbee neon vfpv3 tls 
     CPU implementer : 0x41
     CPU architecture: 7
     CPU variant     : 0x1
     CPU part        : 0xc09
     CPU revision    : 2
     Hardware        : OMAP4 Panda board
     Revision        : 0020
     Serial          : 0000000000000000

# Disk
     ricardo@panda1204:~$ sudo fdisk -l /dev/mmcblk0
     Disk /dev/mmcblk0: 7969 MB, 7969177600 bytes
     128 heads, 32 sectors/track, 3800 cylinders, total 15564800 sectors
     Units = sectors of 1 * 512 = 512 bytes
     Sector size (logical/physical): 512 bytes / 512 bytes
     I/O size (minimum/optimal): 512 bytes / 512 bytes
     Disk identifier: 0x00000000
             Device Boot      Start         End      Blocks   Id  System
     /dev/mmcblk0p1   *          32      147455       73712    c  W95 FAT32 (LBA)
     /dev/mmcblk0p2          147456    15564799     7708672   83  Linux

# Modifications
     apt-get install screen
