This is necessary as the disks are mounted as ReadOnly by default

#### Run 'blkid' to view mounted drives, 'mount' to see how they are mounted
mount -o remount,rw /dev/sda1 /tmp/mnt/SDA

####