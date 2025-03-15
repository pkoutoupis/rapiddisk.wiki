# Welcome to the Official RapidDisk Project Wiki
 
An open source enhanced Linux RAM disk module. This Wiki is intended to serve as a source for RapidDisk related materials which includes installation, setup, configuration, and troubleshooting guides.

## Compatibility

While other distribution may and will work, the RapidDisk collection is officially tested and supported on the following operating system distributions:

* [Red Hat](http://www.redhat.com/)
* [CentOS](http://www.centos.org/)
* [Rocky Linux](https://rockylinux.org/)
* [Ubuntu](http://www.ubuntu.com/)
* [OpenSUSE](http://www.opensuse.org/) 

## Testing

The majority of data integrity testing and benchmarking was accomplished using the fio test utility. Also byte level data volume contents were closely examined via the native hexdump utility and invoked:

`$ hexdump -Cv /dev/rd0 | less`
 
## Additional information

This project is licensed under the [General Public License (GPL) Version 2.0 (v2)](http://www.gnu.org/licenses/gpl-2.0.html). Therefore it is open to contribution from its community of users. If you have any questions or concerns surrounding this project, please do not hesitate to contact me at [devel AT petroskoutoupis DOT com](mailto:devel@petroskoutoupis.com).

## Contributors

I wanted to extend a thank you to all those who have contributed to the RapidDisk project by submitting patches for various things or by helping test code fixes. The list is as follows:

* James Plummer of Stratus Technologies
* Gustaf Ullberg
* Dmitry Trikoz of Stratus Technologies
* Neo
* Efstathiou Efstathios
* Marcel Huber
* Steven Rudolph
* Oliver Rath
* Scott McGillivray
* Boian Berberov
* Shub77
* Matteo Tenca
* betawaffle
* q5sys (JT)
* Andrea Righi
* Andreas Beckmann
* Paolo Pisati

## In The Media

* [Creating and Utilizing a RAM Disk](https://www.linux.org/threads/creating-and-utilizing-a-ram-disk.46239/)
* [Reality 2.0 Episode 119: RapidDisk and Open Source Maintainership](https://www.reality2cast.com/119)
* [Unleashing Accelerated Speeds with RAM Drives (ADMIN Magazine 2021)](https://www.admin-magazine.com/Archive/2021/64/Unleashing-Accelerated-Speeds-with-RAM-Drives)
* [Rethinking RAID (on Linux) (ADMIN Magazine 2021)](https://www.admin-magazine.com/HPC/Articles/Rethinking-RAID-on-Linux)
* [Building a Virtual NVMe Drive (ADMIN Magazine 2020)](https://www.admin-magazine.com/HPC/Articles/Creating-Virtual-SSDs)
* [Linux Journal: New Products (5/2016 Issue 265)](http://downloads.rapiddisk.org/pub/documentation/pr/Linux-Journal-2016-05_RapidDisk.pdf)
* [Linux.com: Introducing RapidDisk 3.0](https://www.linux.com/blog/introducing-rapiddisk-30)
* [Linux Journal: Advanced Hard Drive Caching Techniques (9/2013 Issue 233)](http://www.linuxjournal.com/content/advanced-hard-drive-caching-techniques)
* [Wikipedia: List of RAM drive software](https://en.wikipedia.org/wiki/List_of_RAM_drive_software#RapidDisk)
* [Phoronix: RapidDisk, A New Linux RAM Disk Kernel Module](http://www.phoronix.com/scan.php?page=news_item&px=OTc0Ng)

## Video Tutorials

* [RapidDisk Tutorial: Episode 1 - Installation and General Usage](https://www.youtube.com/watch?v=4rF5HpOsi4k)
* [RapidDisk Tutorial: Episode 2 - NVMe Target Exporting](https://www.youtube.com/watch?v=1P2HnY74fk8)
* [RapidDisk Tutorial: Episode 3 - The Daemon and the API](https://www.youtube.com/watch?v=AVdgvagXplc)
* [RapidDisk Tutorial: Episode 4 - Advanced Topics: Ioctls and User Space Access](https://www.youtube.com/watch?v=7_4m5KfccIE)