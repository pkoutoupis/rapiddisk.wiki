### Why create a new Linux RAM drive module?

The traditional Linux RAM disk can only be statically loaded at boot time with a fixed size for all volumes; no more than 16 MB each. This Megabyte value can be adjusted but the result is still the same. You can reference the [ brd code of the Linux kernel](http://lxr.linux.no/linux/drivers/block/brd.c) for more details on this. Low capacities and not very manageable. I was primarily inspired by the [Solaris implementation](http://src.opensolaris.org/source/xref/onnv/onnv-gate/usr/src/uts/common/io/ramdisk.c) of their ramdisk module and the user land tool to accompany it, ramdiskadm. I was also partly inspired by the [FreeBSD implementation](http://fxr.watson.org/fxr/source/dev/md/md.c?v=FREEBSD8) called md or Memory Disk. My Linux module allows for dynamic creation and removal of RAM-based block devices for high performance computing at sizes varying from 16 MB to as high as 1 TB and larger. Plus it incorporates more up-to-date features and functionality.

Also, all other Linux implementations of RAM disks exist as file systems in memory. These include tmpfs and ramfs. These file systems are not always the most ideal solution to achieving high performance.

### What inspired this project?

Achieving high performance played a big role but it was also a combination of [a project](http://sourceforge.net/apps/mediawiki/rxd/index.php?title=Main_Page) that Petros Koutoupis started as a result of writing an article for a Linux publication about the Linux RAM Disk and the Solaris implementation of their ramdisk module.

### What additional benefits will RapidDisk provide?

Aside from increasing productivity with little to no bottlenecks in accessing data, there is also the opportunity to save costs in cooling. For instance, if a lot of frequently accessed data is moved to a stable and redundant RAM disk, there is less need to access mechanical Hard Disk Drives which contain a lot of movable parts and in turn use a lot more power while generating significant amounts of heat. Data centers around the world invest a lot of money in cooling, to keep their equipment operational in moderately cool and stable temperatures.

### How much memory should I allocate to my RapidDisk volumes?

As much as you see fit to do the job. So long as you do not exceeds the system’s limitations. We are not responsible for misuse or miscalculations and are not responsible for managing that for the user. As the user, you will need to determine how much the operating system will need to manage everything else and how much it can afford to use for our RAM disks.

### Why must I have ZLIB preinstalled to build 1.3B and later?

As mentioned above, to build the rxadm management utility, you will need to have the zlib libraries and zlib development files installed on your host system. As of 1.3, the build links to zlib for compressed archiving and decompressed restoration of rxdsk volumes. The idea is to take an existing volume and compress up to the last allocated sector which the module keeps track of (sent to rxadm via an ioctl() call) to a local file. This concept will save storage space for both the archives and the restored volumes. The latter of which is determined by the the last allocated sector prior to archiving. Note – It is advised to umount the rxdsk volume before archiving.

### Why am I seeing failures in an MD RAID 1 mirror?

I do not know the reason behind this but if you are using an rxdsk block device (alongside a physical block partition or a file configured as a loopback device) in an md RAID 1 mirror, fsync’s sent to the md volume will fail the rxdsk block device. This has been observed with mdadm version 3.1.3-0 (Fedora 14) and 3.1.4 (Ubuntu 11.10) but does not occur on the older releases of Red Hat/ CentOS 5.x with mdadm version 2.6.9-x. This problem is not unique to rxdsk but will also occur with the kernel’s already integrated brd RAM disk module (i.e. /dev/ram0, etc.) and seems to be more related to the md module. Again, this only occurs with a RAID 1 mirror. I also tested RAID levels 0 and 5, both of which do not exhibit the same problems with fsync. Sending an fsync to the rxdsk volume while it is not in an md RAID 1 array will not exhibit any problems. I submitted a bug report for this to the kernel team [here](https://bugzilla.kernel.org/show_bug.cgi?id=42800).

Another thing to note is that on Fedora 14, when configured in the md RAID 1 array, any and all ioctl commands sent to the rxdsk block device will result in the following messages to appear in the kernel log:

`rxdsk: -2146694896 is an unsupported ioctl command`

I cannot explain this either. For whatever reason, even when you disable the md RAID, the ioctl errors still continue to the RAM disk, at least until you detach and re-attach it. These are the only known and documented issues while using an rxdsk volume in an md RAID.

_Update – A fix for this has been addressed in version 2.4. The core issue was that the MD RAID 1 array was routinely sending an I/O command of 0 bytes which would cause a return value (initialized to EIO) to fall through the I/O handling routine and return back to the calling process with an error. Thanks go to Dmitry Trikoz of Stratus Technologies for finding this and providing a solution._

### LVM2: A pvcreate of a RapidDisk volume returns with a “volume not found” error.

In your /etc/lvm/lvm.conf file do a global search for “types =” and add the following line:

`types = [ "rxd", 1 ]`

Then retry the pvcreate command. 

### How much does it cost me to obtain and use RapidDisk?

The best part of this solution is that it is free. It will only cost you a bit of time to learn, test and configure the solution.

### Why should I use this instead of a traditional and persistent Flash Solid State Drive?

Aside from the fact that DRAM performs much better than NAND Flash memory, DRAM’s performance is also consistent. DRAM also does not have a limited cell life which limits its write operations. Flash memory will hit a breaking point once those cells have been written to and it enters its Programmable Erase (PE) cycles. This significantly affects write performance (by more than half at times) and to combat this, vendors resort to tricks such as over provisioning the NAND memory, wear leveling, write coalescing, etc. Although these methods also have an expiration date, that is, at some point, you will start to hit those PE cycles.

Although there is an even scarier concern with NAND technologies, the one thing the vendors of these NAND chips and in turn Flash drives are not divulging to their consumers / users. That is, the Read disturb. This can create data loss or data corruption and not all NAND controllers are equipped to avoid this.

The method used to read NAND flash memory can cause nearby cells in the same memory block to change over time (become programmed). This is known as read disturb. The threshold number of reads is generally in the hundreds of thousands of reads between intervening erase operations. If reading continually from one cell, that cell will not fail but rather one of the surrounding cells on a subsequent read.

One thing that the RapidDisk technologies can do is help alleviate read operations to Flash technology by redirecting all read operations to DRAM instead.

### How does RapidDisk-Cache differ from file/block I/O caching?

Linux does not have a built block I/O cache. All block I/O resides in a temporary buffer until the scheduler schedules the task to the block device. This is similar to running Direct I/O on a file over a file system in which all I/O is immediately dispatched regardless of the scheduler. Now a file system will cache data in the VFS layer but this cache is somewhat small and limited. With RapidDisk / RapidDisk-Cache, you can easily enable 1GB or even 1TB of cache to a slower block device, thus enabling a block based cache.

### How can I autoload the kernel modules at boot time?

To load the RapidDisk and RapidDisk-Cache modules at boot time, you can run the following commands:
 
**Red Hat / Fedora**

    $ echo -ne "\nmodprobe rapiddisk-cache 2>&1 >/dev/null" >> /etc/sysconfig/modules/rapiddisk.modules
    $ echo -ne "#!/bin/sh\nmodprobe dm-crypt 2>&1 >/dev/null" > /etc/sysconfig/modules/dm-crypt.modules
    $ chmod +x /etc/sysconfig/modules/{rapiddisk,dm-crypt}.module

**Ubuntu / Debian**

    $ echo "rapiddisk max_sectors=2048 nr_requests=1024" >> /etc/modules
    $ echo "rapiddisk-cache" >> /etc/modules
    $ echo "dm_mod" >> /etc/modules
    $ echo "dm_crypt" >> /etc/module

**SUSE / OpenSuse**

    $ echo rapiddisk > /etc/modules-load.d/rapiddisk.conf
    $ echo rapiddisk-cache >> /etc/modules-load.d/rapiddisk.conf
    $ echo dm-crypt >> /etc/modules-load.d/rapiddisk.conf
    $ chmod 755 /etc/modules-load.d/rapiddisk.conf
 

### How can I use the RapidDisk-Cache module with the ZFS on Linux project?

Remember, RapidDisk-Cache is a block level caching module. It will only work on the block device. That means, with ZFS it was be mapped directly to a ZVOL and in turn, you need to mount the mapping of that ZVOL. First, you must have a ZPOOL and the create a ZVOL of that ZPOOL:

    $ sudo zpool create -f -O compression=lz4 rpool /dev/sdb /dev/sdc
    $ sudo zfs create -V 100G rpool/vol1

Next create the RapidDisk RAM drive of your desired size and then map it to the ZVOL:

    $ sudo rapiddisk --attach 1024
    $ sudo rapiddisk --rxc-map rxd0 /dev/zvol/rpool/vol1

You can also use the short /dev mapping of the same volume. In this case it would be /dev/zd0.

Finally, all future writes to the volume will have to be through the new caching node name:

    $ sudo mke2fs -F /dev/mapper/rxc_vol1
    $ sudo mount /dev/mapper/rxc_vol1 /mnt/
 

### When I use RapidDisk devices and I create ZPOOL with the ZFS on Linux project, why am I seeing an invalid ioctl 0x2285 in the kernel logs?

This may be alarming at first but note that it does not affect functionality of ZFS over RapidDisk. During the creation of the ZPOOL, the ZFS utilities send an SG_IO ioctl() request (0x2285) to send a SCSI Inquiry command to the underlying devices. This is to determine the type of disk device. The message you will see in the logs will looks something like this:

`Aug 23 13:49:22 unknown0800275CBC7A kernel: [12516.633704] rxd: 0x2285 invalid ioctl.`

Again, this is not a bug or a real issue. All operations will continue as expected. If you wish to further dive into the ZFS code to observe this call, it can be found in the cmd/zpool/zpool_vdev.c file and in the function check_sector_size_database().