# RapidDisk Administration Utility

The RapidDisk user administration utility simplifies the management of the RapidDisk and RapidDisk-Cache modules.

## Manual Page
     RAPIDDISK(1)                    GENERAL COMMANDS                    RAPIDDISK(1)
     
     
     
     NAME
           rapiddisk  -  An  administration  tool to manage the RapidDisk RAM disk
           devices and RapidDisk-Cache mappings.
    
     SYNOPSIS
           rapiddisk [ -h | -v ] function [ parameters: unit | size | src & dest  |
           cache & source | mode ]
    
     DESCRIPTION
           rapiddisk  is  a  RapidDisk module management tool. The tool allows the
           user to list all attached RapidDisk devices, with the ability to dynam‐
           ically  attach  a new RapidDisk block devices and detach existing ones.
           It also is capable of mapping and unmapping an RapidDisk volumes  as  a
           Write-Through or Write Around cache to any block device via the
           RapidDisk-Cache kernel module.
    
       Options
           -h     Invoke the help menu.
    
           -v     Display the version number.
    
       Function
           --attach
                  Dynamically attach new RapidDisk devices.
    
           --detach
                  Dynamically detach RapidDisk devices.
    
           --list List all attached RapidDisk devices.

           --list-json
                  List all attached RapidDisk devices  in  JSON  format  (only  if
                  enabled during compilation).

           --short-list
                  List all attached RapidDisk devices in script friendly format.
    
           --flush
                  Erase all data to a specified RapidDisk device (dangerous).
    
           --resize
                  Dynamically grow the size of an existing RapidDisk device.
    
           --archive
                  Using zlib, archive an RapidDisk device to a data file.
    
           --restore
                  Using zlib, restore an RapidDisk device from  an  archived  data
                  file.
    
           --cache-map
                  Map  an  RapidDisk  device  as  a  caching node to another block
                  device.
    
           --cache-unmap
                  Map an RapidDisk device as  a  caching  node  to  another  block
                  device.
    
           --stat-cache
                  Obtain RapidDisk-Cache Mappings statistics.
    
           --enable-crypt
                  Initialize a storage volume for data encryption. Please store them in
                  /etc/rapiddisk/key, otherwise it will default to the built DES key
                  provided by the utility.
    
           --activate-crypt
                  Activate an encryption volume. Please store them in /etc/rapiddisk/key,
                  otherwise it will default to the built DES key provided by the utility.
    
           --deactivate-crypt
                  Deactivate an encryption volume.
    
       Parameters (if applicable)
           [size] Specify desired size of attaching RAM disk device in MBytes.
    
           [unit] Specify unit number of RAM disk device to detach.
    
           [src]  Source path for archive/restore options.
    
           [dest] Destination path for arcive/restore options.
    
           [cache]
                  Specify RapidDisk node to use as caching volume.
    
           [source]
                  Specify block device to map cache to.
    
           [mode]
                  Write Through (wt) or Write Around (wa) for cache.
    
     EXAMPLES
           rapiddisk --list

           rapiddisk --list-json
    
           rapiddisk --attach 64
    
           rapiddisk --detach rd2
    
           rapiddisk --resize rd2 128
    
           rapiddisk --archive rd0 rd-052911.dat
    
           rapiddisk --restore rd-052911.dat rd0
    
           rapiddisk --cache-map rd1 /dev/sdb
    
           rapiddisk --cache-map rd1 /dev/sdb wt
    
           rapiddisk --cache-unmap rc_sdb
    
           rapiddisk --stat-cache rc_sdb
    
           rapiddisk --flush rd2
    
           rapiddisk --enable-crypt /dev/rd0
    
           rapiddisk --activate-crypt /dev/rd0
    
           rapiddisk --deactivate-crypt /dev/mapper/crypt-rd0
    
     EXIT STATUS
           rapiddisk returns a zero exit status if no error occurs during operation. A
           non- zero value is returned on error.
    
     AUTHORS
           Original version: Petros Koutoupis (petros@petroskoutoupis.com)
    
     SEE ALSO
           View the RapidDisk project page: http://www.rapiddisk.org
    
    
    
     Linux                             Oct 16 2010                         RAPIDDISK(1)

## RapidDisk Management

Through a single management interface (/sys/kernel/rapiddisk/mgmt), the module is configured to dynamically add / remove RAM disks and more, on-the-fly. Such an open source implementation does not exist under Linux! For the most part, general functionality is handled via the rapiddisk administration tool. See RapidDisk-Cache below for details on cache mapping / unmapping RapidDisk RAM volumes as a caching node to slower storage drives for accelerated read performance. More details of usage can be found in the tool’s manual page (man 1 rapiddisk).

To list all attached RapidDisk volumes:

`$ sudo rapiddisk --list`

To list all volumes in JSON format:

    $ rapiddisk --list-json|sed '1,3d'| jq .
    {
      "volumes": [
        {
          "rapidDisk": "rd0",
          "size": 67108864
        },
        {
          "rapidDisk": "rd1",
          "size": 134217728
        },
        {
          "rapidDisk": "rd2",
          "size": 33554432
        },
        {
          "mode": "write-through",
          "rapidDisk-Cache": "rc-wt_sdb",
          "source": "sdb",
          "cache": "rd1"
        }
      ]
    }

To attach a new RapidDisk volume (128 MB in example – Note – All newly attached volumes will appear in the /dev directory path (e.g. /dev/rd0)):

`$ sudo rapiddisk --attach 128`

To detach an existing RapidDisk volume:

`$ sudo rapiddisk --detach rd2`

To resize an existing RapidDisk volume:

`$ sudo rapiddisk --resize rd0 256`

To archive an existing RapidDisk volume (Note – It is advised to unmount the RapidDisk volume before archiving.):

`$ sudo rapiddisk --archive rd0 rd0-bak.dat`

To restore an archived volume to an existing RapidDisk volume:

`$ sudo rapiddisk --restore rd0-bak.dat rd1`

To view the module’s current settings and a volume summary:

`$ cat /sys/kernel/rapiddisk/mgmt`

## RapidDisk-Cache Management

The same rapiddisk administration tool used for RapidDisk is also used to map and unmap RapidDisk-Cache volumes. It essentially formats the command for Device Mapper and then uses (transparent to the administrator) the dmsetup utility. More details of usage can be found in the tool’s manual page (man 1 rapiddisk).

While the rapiddisk administration utility checks for all of these (except for the last) scenarios, it is worth noting the following:

* You are not able to map any device currently in a mapping.
* You are not able unmap a mounted mapping. You must first invoke a umount.
* You are not able to detach an RapidDisk if it is currently in a mapping.
* Every mapping must have an RapidDisk device selected as the caching drive.
* Every mapping must have a typical block device that can be accessed via the /dev directory path selected as the source drive.
* Please do not map one RapidDisk device to another, it defeats the purpose of this module.

Listing all current mappings with detailed information:

    $ sudo rapiddisk --list
    rapiddisk 4.0
    Copyright 2011-2016 Petros Koutoupis
    
    List of RapidDisk device(s):
    
     RapidDisk Device 1: rd0	Size (MB): 128
     RapidDisk Device 2: rd1	Size (MB): 256
     RapidDisk Device 3: rd2	Size (MB): 64
    
    List of RapidDisk-Cache mapping(s):
    
     RapidDisk-Cache Target 1: rc_sdb	Cache: rd1  Target: sdb (WRITETHROUGH)

All newly mapped devices will be accessible from the /dev/mapper directory path. Creating a mapping:

    $ sudo rapiddisk --cache-map rd0 /dev/sdb
    rapiddisk 4.0
    Copyright 2011-2016 Petros Koutoupis

    Command to map rc_sdb with rd0 and /dev/sdb has been sent.
    Verify with "--list"

Removing a mapping:

    $ sudo rapiddisk --cache-unmap rc_sdb
    rapiddisk 4.0
    Copyright 2011-2016 Petros Koutoupis
    
    Command to unmap rc_sdb has been sent.
    Verify with "--list"

Working with a mapping:

    $ sudo mke2fs -F /dev/mapper/rc_sdb
    $ sudo mkdir /mnt/rc_sdb
    $ sudo mount /dev/mapper/rc_sdb /mnt/rc_sdb

Other Device-Mapper specific commands:

    $ sudo dmsetup status rc_sdb
    $ sudo dmsetup table rc_sdb