# Configuring for the RESTful API

The RapidDisk RESTful API utilizes the Fat-Free Framework (f3). This framework requires PHP 5.4 or later. When installed you will need to make the following adjustments.

Create an .htaccess in the /var/www/html/rapiddisk/ directory with the following contents:

    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-l
    RewriteRule .* index.php [L,QSA]

Make an adjustment to the always_populate_raw_post_data in the /etc/php.ini file with the following command:

`# sed -i 's/;always_populate_raw_post_data = -1/always_populate_raw_post_data = -1/g' /etc/php.ini`

Adjust where appropriate but update your /etc/httpd/conf/httpd.conf to the following:

    DocumentRoot "/var/www/html/rapiddisk"
    <Directory "/var/www/html/rapiddisk">
        Options -Indexes +FollowSymLinks +Includes
        AllowOverride All
        Order allow,deny
        Allow from All
    </Directory>

The following configuration are meant for testing purposes only and you will need to configure your Firewall, SELinux, and sudoers file to accommodate your environment:

    # iptables -F
    # setenforce 0
    # echo "Defaults:root      !requiretty" >> /etc/sudoers
    # echo "Defaults:apache    !requiretty" >> /etc/sudoers
    # echo "apache ALL=NOPASSWD: /sbin/rapiddisk" >> /etc/sudoers
 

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