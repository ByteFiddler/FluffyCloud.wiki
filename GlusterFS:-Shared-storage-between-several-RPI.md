Note: Not running Gluster daemon in a Docker container is simpler and performance might be better.

# Setup shared storage with GlusterFS:

## partition
Create a blank partition on each RPI. Use the SDcard where Raspbian is installed or use an USB stick.
This example uses the F2FS file-system, but any other FS which supports [extended file attributes](https://en.wikipedia.org/wiki/Extended_file_attributes) is fine too.

Also make sure Raspbian can handle the FS.

## hosts file
Add the IP and hostnames of the 2 RPIs to each RPIs /etc/host file.

Example:
```
$ tail -n 2 /etc/hosts
192.168.0.20  rpi-1
192.168.0.21  rpi-2
```

## install gluster
```sudo apt-get install glusterfs-server```
