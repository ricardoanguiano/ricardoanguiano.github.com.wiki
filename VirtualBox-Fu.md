Use case:  You have a dual booting Windows/Linux system.  You usually run Windows.  You run a Linux VirtualBox VM guest on the Windows host.  You would like to get access to the physical Linux partitions from the virtual Linux guest.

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

    c:\Program Files\Oracle\VirtualBox>VBoxManage.exe internalcommands createrawvmdk -filename C:\raw-drive-0.vmdk -rawdisk \\.\PhysicalDrive0
    VBoxManage.exe internalcommands createrawvmdk -filename C:\raw-drive-0.vmdk -rawdisk \\.\PhysicalDrive0
    RAW host disk access VMDK file C:\raw-drive-0.vmdk created successfully.

    c:\Program Files\Oracle\VirtualBox>VBoxManage.exe internalcommands createrawvmdk -filename C:\raw-drive-1.vmdk -rawdisk \\.\PhysicalDrive1
    VBoxManage.exe internalcommands createrawvmdk -filename C:\raw-drive-1.vmdk -rawdisk \\.\PhysicalDrive1
    RAW host disk access VMDK file C:\raw-drive-1.vmdk created successfully.

# Attach to Existing VM

1. Move the vmdk files to the folder containing your existing VM's current virtual drives.
2. Edit the existing VM's setup and attach the raw vmdk drives you just created as already existing drives.

# Warning

The virtualbox documentation has a dire but vague warning about data corruption, which I'll paraphrase here.  

1. You are running an operating system on a physical disk.  This is your non-virtual host.
2. You create a raw vmdk for the entire disk containing your operating system.
3. You attempt to boot the already running OS in a VM.
4. You experience massive and unrecoverable data corruption.

In other words, do not run the os you are already running again in a VM.  This is a bad idea.  See also the humorous [Xzibit Yo Dog Meme](http://knowyourmeme.com/memes/xzibit-yo-dawg).

# Partitions vs Full Disks
Isn't there a way to only expose the other, non-host partitions?  Supposedly, but I couldn't get the ``-partitions`` flag to do the right thing.  The commands with that flag and partition number argument still created raw vmdk files that still exposed the entire drive.

# Source
[VirtualBox Manual, Raw Disk Commands](http://www.virtualbox.org/manual/ch09.html#rawdisk)