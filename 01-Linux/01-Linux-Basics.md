# Linux Basics

## Linux File System

Everything starts from:

/

Root directory contains all files and directories.

## Home Directory (~)

~ represents the current user's home directory.

Example:

Mac:
~/ = /Users/adilakshmiburela

Azure Linux VM:
~/ = /home/azureuser


## Navigation Commands

| Command | Purpose |
|---|---|
| pwd | Show current directory |
| ls | List files/directories |
| cd / | Go to root directory |
| cd ~ | Go to home directory |
| cd .. | Move one level up |
| cd - | Go to previous directory |


## File Commands

Create directory:

mkdir scripts

Create file:

touch deploy.sh

Copy:

cp source destination

Move:

mv source destination

Delete:

rm filename


## Linux Permissions

Example:

-rwxr-xr--

r = read
w = write
x = execute

Permission groups:

Owner | Group | Others


## chmod Examples

Add execute permission:

chmod +x deploy.sh

Owner execute only:

chmod u+x deploy.sh

Numeric permissions:

r = 4
w = 2
x = 1

chmod 755 file

Owner  : rwx
Group  : r-x
Others : r-x