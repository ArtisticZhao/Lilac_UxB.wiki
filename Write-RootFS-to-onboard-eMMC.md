## Intro
The onboard eMMC can only access by ZYNQ US+ chip. So we need the ZYNQ to format and write the RootFS image to eMMC. 

Therefore, the ZYNQ core should have the following conditions:
  - a RootFS image or zipped package
  - eMMC driver
  - utils of partitioning and formatting

## Steps

### Prepare the RootFS image
First at all, the ZYNQ should have a way to copy the RootFS image to the memery. Considering the access port of ZYNQ, we can use the Gigabit Ethenet to copy the image.

Due to the fact that the Lilac UxB use the SGMII via SFP port which is not standard interface, we need use the ZCU111 with the same SGMII to build Ethenet connection. So the step of prepare the RootFS image is followed:
 1. Copy the `rootfs.tar.gz` to SD card used by ZCU111, in path `/home/root/`.
 2. Connect the Lilac_UxB and ZCU111 with a KJ30J-SFP cable.
 3. Config the both side of ZYNQs with command `ethtool -s eth0 speed 1000 duplex full autoneg off`.
 4. Config the IP address of two boards with the same network domain
    ```
    # config for ZCU111
    ifconfig eth0 192.168.1.100
    # config for Lilac_UxB
    ifconfig eth0 192.168.1.200
    ```
 5. Use SCP to transmit the image
    ```
    # on ZCU111
    scp rootfs.tar.gz root@192.168.1.200:/home/root
    ```

Now the image copied to the Lilac_UxB's memery.

### Partitioning the eMMC

Use fdisk to partition the eMMC.
```
fdisk /dev/mmcblk0
```

### Format the eMMC

RootFS should loaded on EXT4 filesystem.

```
mkfs.ext4 /dev/mmcblk0p1
```
BTW, the `mkfs.ext4` should enable on the INITFS.

### Write the RootFS image to eMMC
Mount the eMMC partition.
```
mount -t ext4 /dev/mmcblk0p1 /mnt
```
Untar the rootfs to the partition.
```
tar -zxvf rootfs.tar.gz -C /mnt
```

