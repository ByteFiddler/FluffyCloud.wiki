Note: Not running Gluster daemon in a Docker container is simpler and performance might be better.

# Setup shared storage with GlusterFS:

## partition
Create a blank partition on each RPI.

Use the SDcard where Raspbian is installed or use an USB stick.

This example uses the F2FS file-system, but any other FS which supports [extended file attributes](https://en.wikipedia.org/wiki/Extended_file_attributes) is fine too.

Also make sure Raspbian can handle the FS, i. e. install the tools:
```sudo apt-get install f2fs-tools```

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

## Connect Gluster nodes
On each RPI, probe the other:

```sudo gluster peer probe rpi-1```

and

```sudo gluster peer probe rpi-2```

## mount volumes
create a mountpoint for the partition with

```sudo mkdir /mnt/GlusterFS```

Add the partition to /etc/fstab. Something like:

```PARTUUID=c2f6a79d-03 /mnt/GlusterFS f2fs defaults 1 2```