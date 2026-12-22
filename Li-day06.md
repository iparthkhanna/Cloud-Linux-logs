
# Linux Day 06

Disks, Partitions & Mounts

1. Disk space inspection: df -h, du -sh *, lsblk.
2. Disk partitioning: fdisk and parted.
3. Filesystem creation: mkfs.ext4 and mkfs.xfs.
4. Mounting and unmounting: mount, umount.
5. Persistent mounts: /etc/fstab.
6. LVM basics: Physical Volume (PV), Volume Group (VG), Logical Volume (LV).


# Linux Storage Architecture:

Physical / Virtual Disk  -> Raw Hardware
        |
        v
     Partition ->  A sliced section of the disk
        |
        v
    Filesystem -> Organizes data into files and folders
        |
        v
     Mount point  
        |
        v
    /data  -> The folder door you open to access those files


- LVM is just an optional smart-wall system you can put at Layer 2 so you can resize rooms later without tearing down the house.

So, Eg:

Suppose we have 2 seprate 100GB drives a and b
you mount drive a and created /data , later /data ran out of space

even though b is empty we cannot merge them, that where LVM comes in...

1. Physical volume (PV) - Buckets

we make physical disk or partition avaliable for LVM..
 a and b becomes d and e

2. volume group (VG)- we create big pool from those PVs putting them together and that called volume group.
                       linux now do not see one big 200gb pool of space

3. logical volume -> the cup we pour out

4. when it gets full it automatically include the remaining space tp make it large.


# cmds

- Disk Inspection -> lsblk
It list the block devices such as duisk, partitions and logical volume

- lsblk -f

-f = it displays filesystem info , more details about the file.

Eg:

# cmd -> lsblk -f


NAME   FSTYPE  SIZE MOUNTPOINTS
sda            100G
├─sda1 ext4     50G /
└─sda2 ext4     50G /data


Interpretation:
- sda is a disk.
- sda1 and sda2 are partitions.
- ext4 is the filesystem type.
- / and /data are mount points.

# cmd -> lsblk -o NAME,SIZE,TYPE,FSTYPE

to find exact specific details.


# Disk Capacity Inspection:

- cmd -> df -h 
It means disk filesystem, it shows how much space is avaliable and used on mounted filesystems

Eg:
parthkhanna@PARTH:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
none            1.9G     0  1.9G   0% /usr/lib/modules/6.6.87.2-microsoft-standard-WSL2
none            1.9G  4.0K  1.9G   1% /mnt/wsl
drivers         455G  272G  183G  60% /usr/lib/wsl/drivers


df -h /
df -h /home
df -Th -> it also displays filesystem types


-  cmd -> du -sh * 

It is for finding used space by files and dirs.

du -sh *

- -s = summary for each specified item rather than listing every file.
- -h = human-readable sizes.
- * = all non-hidden entries in the current directory.

# Disk Partitioning:

Partitioning divides a disk into logical sections for eg: as admin divides a 500gb disk:

100gb - os
300gb - app
100gb - backup

Partitioning does not itself create a filesystem, these are seprated operations.

fdisk and parted are both Linux command-line tools used to create, delete, and manage disk partitions, with the main difference being how they save changes and support modern large disks.

# A. fdisk -> it is a utility for viewing and managing disk partition tables.

cmd -> sudo fdisk -l 

- fdisk Buffered in memory — nothing touches the disk until you press w (write).

- It have Interactive menu-driven (single-letter commands like n, d, p, w). Hard to script.

- No Resizing .

Cmd -> sudo fdisk -l /dev/sdd = this will open an interactive partition editior.


# B - Parted  -> It is another disk partitioning utility, it supports both MBR and GPT partition tables.

To check parted is installed or not = which parted

- cmd -> sudo parted -l

It supportsd MBR and GPT, it is basically used for spaces more then 2TB, in this less interactive need to write full commands in one line (parted -s) for cloud/ansible scripts.


# Filesystem creation:

mkfs.ext and mkfs.xfs

- ext4 is used for common linux filesystem, widely used for general storage.

- XFS is high performance journaling fs often used for large files.

# A. mkfs.ext4

mkfs means make filesystem

eg: sudo mkfs.ext4 /dev/DEVICE

this creates an ext4 filesystem on the specified device.

# B. mkfs.xfs

eg: sudo mkfs.xfs /dev/DEVICE

# IMP: running mkfs on a device containg data can destroy access to its existing fs and data.
Never run these cmds against /dev/sdd

# Cmds:
truncate -s 256M creates a file with a logical size of 256 MiB. It does not necessarily allocate all 256 MiB physically immediately.

# First create test images: 
parthkhanna@PARTH:~$ cd ~
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$ mkdir -p storage-lab
parthkhanna@PARTH:~$
parthkhanna@PARTH:~$ cd storage-lab
parthkhanna@PARTH:~/storage-lab$
parthkhanna@PARTH:~/storage-lab$ truncate -s 256M disk1.img
parthkhanna@PARTH:~/storage-lab$ ls -lh disk1.img
-rw-r--r-- 1 parthkhanna parthkhanna 256M Dec 13 13:08 disk1.img
parthkhanna@PARTH:~/storage-lab$

Now, create as ext4 fs inside that file

parthkhanna@PARTH:~/storage-lab$ sudo mkfs.ext4 -F disk1.img
[sudo] password for parthkhanna:
mke2fs 1.47.0 (5-Feb-2023)
Discarding device blocks: done
Creating filesystem with 65536 4k blocks and 65536 inodes
Filesystem UUID: af53c5f7-0bee-4298-b06c-b0d6d60841c8
Superblock backups stored on blocks:
        32768

Allocating group tables: done
Writing inode tables: done
Creating journal (4096 blocks): done
Writing superblocks and filesystem accounting information: done

parthkhanna@PARTH:~/storage-lab$ sudo blkid disk1.img
disk1.img: UUID="af53c5f7-0bee-4298-b06c-b0d6d60841c8" BLOCK_SIZE="4096" TYPE="ext4"


Now,
- cmds -> sudo mkfs.ext4 -F disk1.img 

It create file system ext4 in disk1.img and -F its forces the filesystem creation.
Without -F, the utility may refuse to format the image file because it isn't a conventional block device.

- cmds -> sudo blkid disk1.img 

blkid =  identifies block devices and filesystem.

and  UUID is unique identifier assinged to this fs to identify the storage consistently

# What happened is we created dir - storage-lab inside than we created disk1.img  


# Mounting

To use a brand-new hard drive in Linux, you follow a 4-step pipeline: Partition → Format (Filesystem) → Mount → Unmount. Imagine you just bought an empty plot of land (a raw hard drive) and want to store boxes on it. Here is the exact step-by-step process and how it works under the hood (using a safe virtual disk /dev/loop0 in WSL2, since WSL2's built-in /dev/sdb is a read-only system disk with RO=1).

Setup (WSL2 Practice Disk): Create a Fake Raw Disk

Create a 500 MB image file and attach it as a loop device so it behaves like a brand-new writable drive:
bash
fallocate -l 500M /tmp/practice-disk.img
sudo losetup --find --show --partscan /tmp/practice-disk.img
Use code with caution.
Output: It prints the assigned device path (usually /dev/loop0). If yours prints another number like /dev/loop1, replace loop0 below with that number.

Step 1: Check the Raw Disk (lsblk)

First, you inspect the new drive. On a normal server or VM, a new drive is named something like /dev/sdb; in WSL2 practice, it is /dev/loop0. Run lsblk (List Block Devices) to see it:
bash
lsblk /dev/loop0
Use code with caution.
Output: You will see loop0 (500M, RO=0, TYPE=loop) with no sub-items under it. Right now, it is just raw, unusable space.

Step 2: Create a Partition (fdisk)

The Analogy: Putting up fences on your empty land to create a designated yard.
How it works: A raw disk needs a boundary table so the OS knows where data starts and ends. Even if you want to use the whole drive, you still create at least one partition.
bash
sudo fdisk /dev/loop0
Use code with caution.
Inside the fdisk tool, press these keys in order:
1. n (create a new partition)
2. Press Enter 4 times (accept defaults for partition type p, partition number 1, first sector, and last sector)
3. w (write changes to disk and exit)
What happened? Linux just created /dev/loop0p1 (loop devices put a p before the partition number, so loop0p1 is the equivalent of /dev/sdb1 on a regular disk). Verify with lsblk /dev/loop0.

Step 3: Create a Filesystem / Format (mkfs)

The Analogy: Paving the yard and painting numbered parking spaces so you know where each box goes.
How it works: Right now, /dev/loop0p1 is just empty fenced-in space. It has no structure to track file names, permissions, or folders. You must format it with a Filesystem (like ext4 for Linux, or ntfs for Windows).
bash
sudo mkfs.ext4 /dev/loop0p1
Use code with caution.
(mkfs stands for Make Filesystem.)
What happened? Linux wrote an empty index (called an inode table) onto /dev/loop0p1. It is now ready to hold files, though you still can't access it yet.

Step 4: Create a Mount Point & Mount (mkdir & mount)

The Analogy: Building a doorway from your house directly into that paved yard.
How it works: In Linux, everything exists under one single folder tree starting at / (root). To access your new drive, you must attach it to an empty folder.
Create an empty folder (the mount point):
bash
sudo mkdir -p /mnt/mydrive
Use code with caution.
Attach the partition to that folder:
bash
sudo mount /dev/loop0p1 /mnt/mydrive
Use code with caution.
Verify the mount and write a test file onto the new disk:
bash
df -h /mnt/mydrive
echo "stored on loop0p1" | sudo tee /mnt/mydrive/hello.txt
ls /mnt/mydrive
Use code with caution.
How it works behind the scenes: Linux updates a table in its memory (the Virtual File System). From this exact second, whenever you save a file into /mnt/mydrive, the Linux kernel intercepts that action and physically writes the data onto /dev/loop0p1 instead of your main drive.

Step 5: Unmount When Done (umount)

The Analogy: Locking the door before demolishing the yard.
How it works: To make your computer feel fast, Linux doesn't immediately write files to the disk; it holds them in RAM (cache) and writes them in batches.
bash
sudo umount /mnt/mydrive
ls /mnt/mydrive
Use code with caution.
When you run umount, Linux flushes all remaining data from RAM onto /dev/loop0p1, removes the doorway link from /mnt/mydrive, and makes it safe to unplug the drive. (/mnt/mydrive goes back to looking like a normal empty folder, while hello.txt stays saved inside /dev/loop0p1.)

Cleanup (WSL2 Practice Disk)

After finishing practice, detach the virtual disk and remove the temporary image file:
bash
sudo losetup -d /dev/loop0 && rm /tmp/practice-disk.img
Use code with caution.
If you want, I can add a short persistent mounting (/etc/fstab + blkid UUID) section in the same style for your log file.


# Umount -> detaches a mounted filesystem from its mount point.

check that you file is mounted or not -> findmnt /mnt/storage

sudo umount /mnt/storage


# LVM - Logical Volume Management

LVM is used to manager storage flexibly, instead of replying only on fixed-size partitions.

- with the help of LVM, we can combine storage into pool and allocate logical volumes form that pool.


PV - Physical Volume (Disk 1, 2, 3)

VG - Volume Group (It combines the avaliable PV storage into storage pool)

LV - Logical Volumes (Storage allocated from the volume group)
	LV1 : 100GB, LV2: 200GB, LV3: 100GB

File System -> Mount Point

# Commands:

Common LVM commands
These are the commands you'll encounter:
Command				Purpose

pvcreate	Initialise a device as an LVM physical volume
pvs		Display physical volumes
vgcreate	Create a volume group
vgs		Display volume groups
lvcreate	Create a logical volume
lvs		Display logical volumes
lvextend	Extend a logical volume
vgextend	Add another physical volume to a volume group..

