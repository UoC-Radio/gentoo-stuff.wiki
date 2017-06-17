Once you've booted to the minimal-install cd or the livedvd (for the rest of this guide, minimal-install is assumed), make sure you can see your hard disk drive, it should be on /dev/sda, if not type 'dmesg' on the console and try to figure out what happened.

## Objectives
* Create a Guid Partition Table (GPT) which allows for better handling of partitions and is compatible with UEFI. However we want to keep the first block (512bytes) untouched and also provide some space in the beginning of the disk, in order to be compatible with BIOSes that don't recognize it. The first part is done automatically and is called protective GPT, the second is done during partitioning for non-UEFI systems, so that we can put GRUB there.
* Create an ESP (EFI System Partition) so that we can use the kernel's EFI stub functionality, put the kernel image there and have the system's UEFI execute it directly, without any bootloader in the middle. That's only for systems with UEFI, but it doesn't hurt to do it anyway since you can put the disk on a new system in the future without having to re-partition it in order to support this feature.
* Create one partition for / (the root partition) and one for /var that holds variable files. We do that to reduce fragmentation and mitigate any possible data corruption in / in case the power goes down unexpectedly. Note that normally we would also create a partition for /home but in our setup /home is on a NAS so it's a network filesystem.
* Since /var will also handle ccache and some big portage builds (we put most of them on tmpfs as we'll see later on), it's suggested to be at least 8GB.
* We don't create a swap partition, our hosts have enough ram (not much is needed anyway, it's mostly the browser that uses it) + we use SSDs so we don't want to stress them with unnecessary writes.

## Partitioning
First we fire up parted, it should be on the minimal-install cd.

`parted -a optimal /dev/sda`

Then we create the GPT

`mklabel gpt`

Set units to mib (Mebibyte) so that we don't have to worry about multiplying with 1024etc

`unit mib`

Now for the first partition for BIOS compatibility (this is where GRUB goes). It's the reserved free space mentioned above, 5MB is enough.

`mkpart primary 1 5`

`name 1 grub`

`set 1 bios_grub on`

Then comes the ESP, 150MB should be more than enough, actually even 10 should be ok but let's be future-proof, you might want to put other OSes or kernel images there in the future.

`mkpart primary 5 155`

`name 2 boot`

`set 2 boot on`

Then comes the /var partition, 8GB should be ok

`mkpart primary 155 8155`

`name 3 var`

And finaly /, -1 means to the end of the disk

`mkpart primary 8155 -1`

`name 4 rootfs`

We are done, print the partition table to verify that everything is as expected and quit parted.

## Formatting
For / and /var we'll use ext4, for ESP we have to use fat32 (it comes from the standard) and the first one is not really a file system but empty space so don't format it.

`mkfs.fat -F 32 /dev/sda2`

`mkfs.ext4 /dev/sda3`

`mkfs.ext4 /dev/sda4`

## Mounting the filesystems
In order to proceed with the installation we need to mount the filesystems we created somewhere in the expected hierarchy. Start by mounting rootfs to /mnt/gentoo

`mount /dev/sda4 /mnt/gentoo`

Now create boot mount point and mount the filesystem there

`mkdir /mnt/gentoo/boot`

`mount /dev/sda2 /mnt/gentoo/boot`

Finally create var mountpoint and mount the filesystem there

`mkdir /mnt/gentoo/var`

`mount /dev/sda3 /mnt/gentoo/var`

### For more infos
https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Disks