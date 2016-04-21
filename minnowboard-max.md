OS
========================================================================
     No LSB modules are available.
     Distributor ID: Ubuntu
     Description:    Ubuntu 16.04 LTS
     Release:        16.04
     Codename:       xenial

Memory
========================================================================
		   total        used        free      shared  buff/cache   available
     Mem:        1955604      624056      196480      241908     1135068     1042108
     Swap:       1998812       47140     1951672


CPU
========================================================================
     ricardo@minnow1604:~$ cat /proc/cpuinfo
     processor       : 0
     vendor_id       : GenuineIntel
     cpu family      : 6
     model           : 55
     model name      : Intel(R) Atom(TM) CPU  E3825  @ 1.33GHz
     stepping        : 9
     cpu MHz         : 3078.553
     cache size      : 512 KB
     physical id     : 0
     siblings        : 2
     core id         : 0
     cpu cores       : 2
     apicid          : 0
     initial apicid  : 0
     fpu             : yes
     fpu_exception   : yes
     cpuid level     : 11
     wp              : yes
     flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc aperfmperf pni pclmulqdq dtes64 monitor ds_cpl vmx est tm2 ssse3 cx16 xtpr pdcm sse4_1 sse4_2 movbe popcnt tsc_deadline_timer aes rdrand lahf_lm 3dnowprefetch tpr_shadow vnmi flexpriority ept vpid tsc_adjust smep erms dtherm arat
     bugs            :
     bogomips        : 2664.00
     clflush size    : 64
     cache_alignment : 64
     address sizes   : 36 bits physical, 48 bits virtual
     power management:

     processor       : 1
     vendor_id       : GenuineIntel
     cpu family      : 6
     model           : 55
     model name      : Intel(R) Atom(TM) CPU  E3825  @ 1.33GHz
     stepping        : 9
     cpu MHz         : 535.855
     cache size      : 512 KB
     physical id     : 0
     siblings        : 2
     core id         : 2
     cpu cores       : 2
     apicid          : 4
     initial apicid  : 4
     fpu             : yes
     fpu_exception   : yes
     cpuid level     : 11
     wp              : yes
     flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc aperfmperf pni pclmulqdq dtes64 monitor ds_cpl vmx est tm2 ssse3 cx16 xtpr pdcm sse4_1 sse4_2 movbe popcnt tsc_deadline_timer aes rdrand lahf_lm 3dnowprefetch tpr_shadow vnmi flexpriority ept vpid tsc_adjust smep erms dtherm arat
     bugs            :
     bogomips        : 2664.00
     clflush size    : 64
     cache_alignment : 64
     address sizes   : 36 bits physical, 48 bits virtual
     power management:


Disk
========================================================================
     # fdisk -l /dev/sda
     Disk /dev/sda: 232.9 GiB, 250059350016 bytes, 488397168 sectors
     Units: sectors of 1 * 512 = 512 bytes
     Sector size (logical/physical): 512 bytes / 512 bytes
     I/O size (minimum/optimal): 512 bytes / 33553920 bytes
     Disklabel type: gpt
     Disk identifier: A0AE7EDB-3ABA-4FE7-BC37-1D06028760DF

     Device         Start       End   Sectors   Size Type
     /dev/sda1      65535   1048559    983025   480M EFI System
     /dev/sda2    1048560 484369184 483320625 230.5G Linux filesystem
     /dev/sda3  484369185 488366819   3997635   1.9G Linux swap
