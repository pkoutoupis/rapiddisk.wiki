# Configuring for the RESTful API

The RapidDisk RESTful API is exposed through the rapiddiskd daemon. The default port is 9118, however, you can specify the port during execution. You can also start this daemon manually or via systemd:

After installation, to start the service via systemd:

    $ sudo systemctl start rapiddiskd.service

To check the status of the service via systemd:

    $ sudo systemctl status rapiddiskd.service


To stop the service via systemd:

    $ sudo systemctl stop rapiddiskd.service


To start the service at boot via systemd:

    $ sudo systemctl enable rapiddiskd.service


 

# The API

## GET /v1/listAllRapidDiskVolumes

Obtain a list of all RapidDisk / RapidDisk-Cache Volumes.

    {
       "volumes": [
           {
               "rapidDisk": "rxd0",
               "size": 67108864
           },
           {
               "rapidDisk": "rxd1",
               "size": 134217728
           },
           {
               "rapidDisk-Cache": "rxc0",
               "cache": "rxd0",
               "source": "sdb"
           }
       ]
    }

## GET /v1/showRapidDiskCacheStatistics/@cache

Where @cache is the RapidDisk-Cache node name (i.e. rxc0).

    {
       "errorCode": 0,
       "message": "reads(83) writes(0) cache hits(0) replacement(0) write replacement(0) read invalidates(0) write invalidates(0) uncached reads(83) uncached writes(0) disk reads(83) disk writes(0) cache reads(0) cache writes(0)"
    }

## POST /v1/createRapidDisk

    { 
      "size" : 64
    }

The return is an error code alongside the execution message.

## PUT /v1/resizeRapidDisk

    { 
      "rapidDisk" : "rxd0",
      "size" : 128
    }

The return is an error code alongside the execution message.

## POST /v1/createRapidDiskCacheMapping

    { 
      "rapidDisk" : "rxd0",
      "sourceDrive" : "/dev/sdb"
    }

The return is an error code alongside the execution message.

## DELETE /v1/removeRapidDisk/@disk

Where @disk is the RapidDisk node name (i.e. rxd0).
The return is an error code alongside the execution message.

## DELETE /v1/removeRapidDiskCacheMapping/@cache

Where @cache is the RapidDisk-Cache node name (i.e. rxc0).
The return is an error code alongside the execution message.