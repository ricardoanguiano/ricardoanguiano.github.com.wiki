# Partition Listing

	c:\Program Files\Oracle\VirtualBox>VBoxManage.exe internalcommands listpartitions -rawdisk \\.\PhysicalDrive0
	VBoxManage.exe internalcommands listpartitions -rawdisk \\.\PhysicalDrive0
	Number  Type   StartCHS       EndCHS      Size (MiB)  Start (Sect)
	1       0x07  0   /1  /2   1023/254/63        102328           64
	2       0x83  1023/0  /1   1023/254/63        137768    209567925
	3       0x82  1023/0  /1   1023/254/63          4094    491717520

	c:\Program Files\Oracle\VirtualBox>VBoxManage.exe internalcommands listpartitions -rawdisk \\.\PhysicalDrive1
	VBoxManage.exe internalcommands listpartitions -rawdisk \\.\PhysicalDrive1
	Number  Type   StartCHS       EndCHS      Size (MiB)  Start (Sect)
	1       0x83  0   /32 /33  385 /80 /63        476939         2048

# Raw VMDK Creation

	c:\Program Files\Oracle\VirtualBox>VBoxManage.exe internalcommands createrawvmdk -filename C:\raw-1204-root.vmdk -rawdisk \\.\PhysicalDrive0 -partitions 2
	VBoxManage.exe internalcommands createrawvmdk -filename C:\raw-1204-root.vmdk -rawdisk \\.\PhysicalDrive0 -partitions 2
	RAW host disk access VMDK file C:\raw-1204-root.vmdk created successfully.

	c:\Program Files\Oracle\VirtualBox>VBoxManage.exe internalcommands createrawvmdk -filename C:\raw-1204-swap.vmdk -rawdisk \\.\PhysicalDrive0 -partitions 3
	VBoxManage.exe internalcommands createrawvmdk -filename C:\raw-1204-swap.vmdk -rawdisk \\.\PhysicalDrive0 -partitions 3
	RAW host disk access VMDK file C:\raw-1204-swap.vmdk created successfully.

	c:\Program Files\Oracle\VirtualBox>VBoxManage.exe internalcommands createrawvmdk -filename C:\raw-1204-scratch-whole-disk.vmdk -rawdisk \\.\PhysicalDrive1 
	VBoxManage.exe internalcommands createrawvmdk -filename C:\raw-1204-scratch-whole-disk.vmdk -rawdisk \\.\PhysicalDrive1 
	RAW host disk access VMDK file C:\raw-1204-scratch-whole-disk.vmdk created successfully.

# Source
[VirtualBox Manual, Raw Disk Commands](http://www.virtualbox.org/manual/ch09.html#rawdisk)