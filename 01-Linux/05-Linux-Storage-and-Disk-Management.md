# Linux Storage and Disk Management

## Overview

Linux storage management is an important skill for Cloud Engineers because production issues often involve:

- Disk space exhaustion
- Application unable to write files
- New disk attachment
- Filesystem issues
- Mount failures
- Log files consuming storage

In Azure environments, this knowledge is used while managing:

- Azure Managed Disks
- Linux Virtual Machines
- Application data disks
- Database storage
- Log storage

---

# Linux Storage Architecture

A typical storage flow:


Azure Managed Disk
|
|
v
Linux Block Device
(/dev/sdb)
|
|
v
Partition
(/dev/sdb1)
|
|
v
Filesystem
(ext4/xfs)
|
|
v
Mount Point
(/data)
|
|
v
Application Data

---

# 1. Checking Disk Space

## Command

```bash
df -h

Purpose
Shows filesystem disk usage in a human-readable format.

Example:
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        64G   40G   24G  63% /

Understanding Output
Column	Meaning
Filesystem	Disk partition
Size	Total disk size
Used	Used space
Avail	Available space
Use%	Disk usage percentage
Mounted on	Mount location


Production Scenario
Alert:
Azure VM Disk Usage > 90%

First check:
df -h

Example:
/dev/sda1 64G 61G 3G 95%

Finding:

Disk is almost full.
2. Finding Large Files and Directories
Command
du -sh *

Purpose
Shows size of files and directories.

Example:
cd /var

du -sh *

Output:
45G log
5G  lib
200M cache

Finding:

/var/log is consuming storage.
Difference Between df and du
Command	Purpose
df -h	Shows filesystem usage
du -sh	Shows directory/file usage


Remember:
df
 |
 |-- How full is my disk?


du
 |
 |-- Who is consuming my disk?

3. Checking Attached Disks
Command
lsblk

Purpose
Lists block devices attached to Linux.

Example:
NAME   SIZE TYPE MOUNTPOINT

sda     64G disk
└─sda1  63G part /

sdb    500G disk

Azure Scenario
A new Azure Managed Disk is attached.

Check:
lsblk

Before:
sda 64G

After:
sda 64G
sdb 500G

Linux can see the new disk.
4. Filesystems
A filesystem controls how data is stored.

Common Linux filesystems:
Filesystem	Usage
ext4	Common Linux filesystem
xfs	Enterprise Linux systems
nfs	Network filesystem


Check filesystem type:
df -T

Example:
Filesystem Type
/dev/sda1 ext4

5. Creating a Filesystem
For a new disk:
mkfs.ext4 /dev/sdb1

Purpose:

Creates an ext4 filesystem.

Example:
New Disk
   |
   |
No filesystem
   |
   |
mkfs.ext4
   |
   |
Ready to mount

⚠️ Warning:

mkfs removes existing data.

Use only on new disks or when intentionally formatting.
6. Mounting a Disk
What is Mounting?
Mounting connects a filesystem to a directory.

Example:

Before:
Disk

/dev/sdb1

(Not accessible)

After:
/dev/sdb1

     |
     v

/data

     |
     v

Application

Create Mount Point
mkdir /data

Mount Disk
mount /dev/sdb1 /data

Verify Mount
df -h

Example:
/dev/sdb1 500G /data

7. Unmounting a Disk
Command:
umount /data

Purpose:

Safely disconnects the filesystem.
8. Persistent Mounts Using /etc/fstab
Problem
Manual mount:
mount /dev/sdb1 /data

will disappear after reboot.
Solution
Configure:
/etc/fstab

Example:
UUID=xxxx /data ext4 defaults 0 2

During boot:
Linux starts
      |
      |
Reads /etc/fstab
      |
      |
Mounts disk automatically

9. Finding Disk UUID
Command:
blkid

Example:
/dev/sdb1 UUID="abc123" TYPE="ext4"

Use UUID in /etc/fstab.
10. Testing fstab Configuration
Command:
mount -a

Purpose:

Tests all entries in /etc/fstab.

If no error:

Configuration is correct.
Production Troubleshooting Scenarios
Scenario 1: Disk Full
Problem:
No space left on device

Steps:

Check usage:
df -h

Find large directories:
du -sh /*

Check logs:
du -sh /var/log/*

Fix:
- Remove unnecessary files
- Archive logs
- Increase disk size
Verify:
df -h

Scenario 2: Azure Disk Attached But Not Available
Problem:

New disk attached but application cannot use it.

Troubleshooting:

Check disk:
lsblk

Create filesystem:
mkfs.ext4 /dev/sdb1

Create mount point:
mkdir /data

Mount:
mount /dev/sdb1 /data

Verify:
df -h

Scenario 3: Mount Missing After Reboot
Problem:

Application cannot access data after restart.

Check:
df -h

Check configuration:
cat /etc/fstab

Check disks:
lsblk

Find UUID:
blkid

Test:
mount -a

Scenario 4: Permission Issue on Mounted Disk
Problem:

Application receives:
Permission denied

Check:
ls -ld /data

Fix ownership:
chown appuser:appuser /data

Fix permissions:
chmod 755 /data

Azure Cloud Engineer Connection
Linux storage knowledge is used for:
- Azure VM data disks
- Application storage
- Database disks
- Log storage
- Backup volumes
- Monitoring agents
Typical workflow:
Azure Portal
      |
Create Managed Disk
      |
Attach to VM
      |
lsblk
      |
Filesystem
      |
Mount
      |
fstab
      |
Application Usage

Interview Questions
Q1. How do you check disk usage in Linux?
Answer:
df -h

Q2. Difference between df and du?
Answer:
df:
Shows filesystem usage.

du:
Shows directory/file size.

Q3. How do you check attached disks?
Answer:
lsblk

Q4. How do you make a mount persistent?
Answer:
/etc/fstab

Q5. Why use UUID instead of /dev/sdb1?
Answer:

Device names can change after reboot.

UUID provides a unique and stable disk identifier.
Day 6 Summary
Commands learned:
df -h
du -sh
lsblk
mount
umount
mkfs
blkid
mount -a
cat /etc/fstab

