# Welcome to the Official RapidDisk Project Wiki
 
An open source enhanced Linux RAM disk module. This Wiki is intended to serve as a source for RapidDisk related materials which includes installation, setup, configuration, and troubleshooting guides.

## Compatibility

While other distribution may and will work, the RapidDisk collection is officially tested and supported on the following operating system distributions:

* [Red Hat](http://www.redhat.com/)
* [CentOS](http://www.centos.org/)
* [Ubuntu](http://www.ubuntu.com/)
* [OpenSUSE](http://www.opensuse.org/) 

## Testing

The majority of data integrity testing and benchmarking was accomplished using the fio test utility. Also byte level data volume contents were closely examined via the native hexdump utility and invoked:

`$ hexdump -Cv /dev/rd0 | less`
 
## Additional information

This project is licensed under the [General Public License (GPL) Version 2.0 (v2)](http://www.gnu.org/licenses/gpl-2.0.html). Therefore it is open to contribution from its community of users. If you have any questions or concerns surrounding this project, please do not hesitate to contact me at [devel AT petroskoutoupis DOT com](mailto:devel@petroskoutoupis.com).

