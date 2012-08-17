Purchase Date
========================================================================
* 7/28/2000.

OS
========================================================================

     root@ducor:~# lsb_release -a
     No LSB modules are available.
     Distributor ID: Ubuntu
     Description:    Ubuntu 12.04.1 LTS
     Release:        12.04
     Codename:       precise

Memory
========================================================================
     root@ducor:~# free
		  total       used       free     shared    buffers     cached
     Mem:        507344     448884      58460          0      40436     347040
     -/+ buffers/cache:      61408     445936
     Swap:       506876        268     506608

CPU
========================================================================
     root@ducor:~# cat /proc/cpuinfo 
     processor       : 0
     vendor_id       : GenuineIntel
     cpu family      : 6
     model           : 8
     model name      : Pentium III (Coppermine)
     stepping        : 3
     microcode       : 0x10
     cpu MHz         : 731.028
     cache size      : 256 KB
     fdiv_bug        : no
     hlt_bug         : no
     f00f_bug        : no
     coma_bug        : no
     fpu             : yes
     fpu_exception   : yes
     cpuid level     : 2
     wp              : yes
     flags           : fpu vme de pse tsc msr pae mce cx8 mtrr pge mca cmov pse36 mmx fxsr sse up
     bogomips        : 1462.05
     clflush size    : 32
     cache_alignment : 32
     address sizes   : 36 bits physical, 32 bits virtual
     power management:

Disk
========================================================================
     root@ducor:~# fdisk -l /dev/sda

     Disk /dev/sda: 20.0 GB, 20020396032 bytes
     255 heads, 63 sectors/track, 2434 cylinders, total 39102336 sectors
     Units = sectors of 1 * 512 = 512 bytes
     Sector size (logical/physical): 512 bytes / 512 bytes
     I/O size (minimum/optimal): 512 bytes / 512 bytes
     Disk identifier: 0xd1e6d1e6

	Device Boot      Start         End      Blocks   Id  System
     /dev/sda1   *        2048    38086655    19042304   83  Linux
     /dev/sda2        38086656    39100415      506880   82  Linux swap / Solaris

Modifications
========================================================================

Package Mirror
------------------------------------------------------------------------
* /etc/apt/sources.list 
* Move original to sources.list.ori.
* Replace with http://tinyurl.com/ucdprecise for fast local mirror.

Serial Console
------------------------------------------------------------------------
* Create config file.

/etc/init/ttyS0.conf:

     start on stopped rc RUNLEVEL=[2345] and (
		 not-container or
		 container CONTAINER=lxc or
		 container CONTAINER=lxc-libvirt)
     stop on runlevel [!2345]
     respawn
     exec /sbin/getty -L 115200 ttyS0 vt100

SSH
------------------------------------------------------------------------
* /etc/ssh/sshd_config
* Listen on port 8080.
* Limit users with AllowUsers.

Framebuffer
------------------------------------------------------------------------
* Disable framebuffer, then run update-grub.

/etc/default/grub:

     GRUB_CMDLINE_LINUX="vga=normal nomodeset"
