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

## GET /v1/checkServiceStatus

ex) curl -s --output - 127.0.0.1:9118/v1/checkServiceStatus|jq .

status code: 200 (on success)

Check the status of the daemon. Example output:

    { 
      "status": "OK",
      "version": "7.0.0"
    }

## GET /v1/listAllResources

ex) curl -s --output - 127.0.0.1:9118/v1/listAllResources|jq .

status code: 200 (on success)

Retrieve system resource information. Example output:

    { 
      "resources": [
        { 
          "memory": [
            { 
              "mem_total": 2084130816,
              "mem_free": 229003264
            }
          ]
        },
        { 
          "volumes": [
            { 
              "device": "sda",
              "size": 26843545600,
              "vendor": "ATA",
              "model": "VBOX"
            }
          ]
        }
      ]
    }

## GET /v1/listRapidDiskVolumes

ex) curl -s --output - 127.0.0.1:9118/v1/listRapidDiskVolumes|jq .

status code: 200 (on success)

Retrieve rapiddisk/cache information. Example output:

    { 
      "volumes": [
        { 
          "rapiddisk": [
            { 
              "device": "rd1",
              "size": 67108864
            },
            {
              "device": "rd0",
              "size": 67108864
            }
          ]
        },
        {
          "rapiddisk_cache": [
            {
              "device": "rc-wa_loop7",
              "cache": "rd0",
              "source": "loop7",
              "mode": "write-around"
            }
          ]
        }
      ]
    }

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