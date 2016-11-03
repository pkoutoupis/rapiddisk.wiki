# RapidDisk kernel module ioctls

This section contains a list of all supported IOCTL commands for an rxdsk created volume.

## Currently supported

As defined in include/linux/fs.h:

* BLKGETSIZE
* BLKGETSIZE64
* BLKPBSZGET
* BLKBSZGET
* BLKSSZGET
* BLKFLSBUF

As defined in the rxdsk.c source file of the module, the following are for special cases:

* #define INVALID_CDQUERY_IOCTL 0×5331
* #define RD_GET_STATS 0×0529

The INVALID_CDQUERY_IOCTL macro was implemented to work around an issue surfaced in later versions of udev in which, udev is unsure of the type of device and assuming that it may be a CDROM device, it sends an CDROM_GET_CAPABILITY (defined in include/linux/cdrom as 0×5331). This causes a couple of problems when creating an accessing the rxdsk block node. The macro was defined so we can appropriately return an -EINVAL upon detection.

The RD_GET_STATS macro was implemented for possible future support of obtaining statistics for that RapidDisk volume but for now, it only reports the maximum accessed sector (max_blk_alloc in the rdsk_device structure) for archival/restoring support in the rapiddisk administration utility.

# RapidDisk Return Values

Each supported command will return its respective values. The RapidDisk block device will return an -ENOTTY if the command is not supported.