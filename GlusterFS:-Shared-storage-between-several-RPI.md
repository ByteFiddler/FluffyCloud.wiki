_Note: Not running Gluster daemon in a Docker container is simpler and performance might be better._

# Setup shared storage with GlusterFS

## Hosts file
Add the IP and hostnames of the 2 RPIs to each RPIs /etc/host file.

Example:
```
$ tail -n 2 /etc/hosts
192.168.0.20  rpi-1
192.168.0.21  rpi-2
```

## Partition
_Note: Gluster complains when shared volumes are created on the root partition. This can be overriden with --force._

**Preparation:**

On each RPI: Create a blank partition on each RPI. Use the SDcard where Raspbian is installed or use an USB stick.

**Info**

This example uses the F2FS file-system, but any other FS which supports [extended file attributes](https://en.wikipedia.org/wiki/Extended_file_attributes) is fine too. Also make sure Raspbian can handle the FS, i. e. install the tools.

## Initial setup
On each RPI: run ...
```
# the partition as variable
PART=/dev/mmcblk0p3

# gluster volume name
VOL=kura

# mountpoint for partition
MOUNT_PART=/mnt/gluster

# mountpoint for gluster volume
MOUNT_VOL=/mnt/$VOL

# format partition
sudo apt-get --yes install f2fs-tools
sudo mkfs.f2fs -l gluster $PART

# create mountpoint for partition and mount it
sudo mkdir -p $MOUNT_PART
echo "$PART $MOUNT_PART f2fs defaults 1 2" | sudo tee -a /etc/fstab > /dev/null
sudo mount $MOUNT_PART

# install gluster
sudo apt-get --yes install glusterfs-server

# folder for gluster volume inside partition
sudo mkdir -p $MOUNT_PART/$VOL

# mountpoint for gluster volume
sudo mkdir -p $MOUNT_VOL

# restart gluster daemon to make sure
sudo systemctl restart glusterfs-server.service
```

## Gluster cluster setup
After setup on all RPIs - run on each RPI ...

```
# all RPIs hostnames, space separated
NODES="RaspbianPi3Bplus raspberrypi"

# probe other nodes
for node in $NODES; do
  if [ $node != $(hostname) ]; then
    sudo gluster peer probe $node
  fi
done
```

## Gluster volume
On one RPI, run ...

```
# all RPIs hostnames, space separated
NODES="RaspbianPi3Bplus raspberrypi"

# gluster volume name
VOL=kura

# mountpoint for partition
MOUNT_PART=/mnt/gluster

sudo gluster volume create $VOL replica $(echo $NODES | wc -w) ${NODES// /:$MOUNT_PART\/$VOL }:$MOUNT_PART/$VOL
sudo gluster volume start $VOL
```

## Mount Gluster volume
On each RPI, mount the volume with:
```
# gluster volume name
VOL=kura

# mountpoint for gluster volume
MOUNT_VOL=/mnt/$VOL

# add volume to fstab
echo "$(hostname):/$VOL $MOUNT_VOL glusterfs defaults,_netdev,noauto,x-systemd.automount 0 0" | sudo tee -a /etc/fstab > /dev/null

# mount volume
sudo mount $MOUNT_VOL
```

# Test
Create a file in /mnt/kura on one RPI:
```
sudo touch /mnt/kura/test
```

It should show up on the other RPIs:
```
ls /mnt/kura/test
sudo rm /mnt/kura/test
```