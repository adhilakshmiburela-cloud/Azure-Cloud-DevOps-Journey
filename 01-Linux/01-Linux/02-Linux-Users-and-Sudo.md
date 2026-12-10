Sure bro 👍 Here is the **complete Day 2 notes in one single block**. Just copy everything below into:

```text
01-Linux/02-Linux-Users-and-Sudo.md
```

```markdown
# Linux Users, Groups and sudo

## 1. Checking Current User

### whoami

Command:

```bash
whoami
```

Purpose:

- Displays the currently logged-in username.

Example:

```bash
whoami
```

Output:

```text
azureuser
```

---

# 2. User Information

## id command

Command:

```bash
id
```

Purpose:

Shows:

- User ID (UID)
- Group ID (GID)
- User group memberships

Example:

```text
uid=1000(azureuser) gid=1000(azureuser) groups=1000(azureuser),27(sudo)
```

Understanding:

### UID

```text
uid=1000(azureuser)
```

- UID means User ID.
- Every Linux user has a unique UID.

Common values:

```text
0     → root user
1000  → first normal Linux user (commonly)
```

---

### GID

```text
gid=1000(azureuser)
```

- GID means Group ID.
- Represents the user's primary group.

---

### Groups

```text
groups=1000(azureuser),27(sudo)
```

Shows all groups the user belongs to.

Example:

```text
sudo
```

means the user can execute administrative commands.

---

# 3. Root User

## What is root?

`root` is the superuser in Linux.

Root has complete control over the operating system.

Root can:

- Install software
- Create and delete users
- Modify system files
- Change permissions
- Start and stop services

---

## Root UID

The root user always has:

```text
UID = 0
```

Example:

```text
uid=0(root)
```

Remember:

```text
0 = root = full access
```

---

# 4. sudo Command

## What is sudo?

`sudo` means:

```text
Super User Do
```

It allows a normal user to execute commands with root privileges.

Example:

Without sudo:

```bash
apt install nginx
```

May fail because normal users cannot modify system files.

With sudo:

```bash
sudo apt install nginx
```

The command runs with administrator privileges.

---

## Why use sudo?

Using sudo is preferred over directly logging in as root because:

- Better security
- Tracks user activity
- Reduces accidental changes
- Provides temporary elevated access

---

# 5. File Ownership

Every Linux file has:

1. Owner
2. Group
3. Permissions

Example:

```text
-rwxr-xr-x 1 azureuser developers deploy.sh
```

Breakdown:

```text
Owner  : azureuser
Group  : developers
```

Permissions:

```text
-rwx | r-x | r-x

Owner | Group | Others
```

Meaning:

| User | Permission |
|------|------------|
| Owner | Read + Write + Execute |
| Group | Read + Execute |
| Others | Read + Execute |

---

# 6. Changing Ownership

## chown command

`chown` means:

```text
change owner
```

Syntax:

```bash
chown <owner> <file>
```

Example:

```bash
chown azureuser deploy.sh
```

Before:

```text
-rwxr-xr-x 1 root root deploy.sh
```

After:

```text
-rwxr-xr-x 1 azureuser root deploy.sh
```

Owner changes from root to azureuser.

---

## Change Owner and Group Together

Command:

```bash
chown azureuser:developers deploy.sh
```

Result:

```text
Owner  = azureuser
Group  = developers
```

---

# 7. Linux Permissions Reminder

Linux permissions:

```text
r = read
w = write
x = execute
```

Example:

```text
-rwxr-xr-x
```

Breakdown:

```text
rwx | r-x | r-x

Owner | Group | Others
```

Owner:

```text
Read + Write + Execute
```

Group:

```text
Read + Execute
```

Others:

```text
Read + Execute
```

---

# 8. chmod vs chown

## chmod

Used to change permissions.

Example:

```bash
chmod 755 deploy.sh
```

Result:

```text
rwxr-xr-x
```

---

## chown

Used to change ownership.

Example:

```bash
chown azureuser deploy.sh
```

Changes:

```text
Owner → azureuser
```

---

# 9. Azure Linux VM Real Scenario

## Problem

Deployment script fails:

```text
Permission denied
```

## Troubleshooting Steps

### Step 1: Check current user

```bash
whoami
```

Example:

```text
azureuser
```

---

### Step 2: Check file permissions

```bash
ls -l deploy.sh
```

Example:

```text
-rw-r--r-- deploy.sh
```

The file does not have execute permission.

---

### Step 3: Add execute permission

```bash
chmod u+x deploy.sh
```

---

### Step 4: Fix ownership if required

```bash
sudo chown azureuser deploy.sh
```

---

# Interview Questions

## Q1. How do you check the current logged-in user?

Answer:

```bash
whoami
```

---

## Q2. What is UID 0?

Answer:

UID 0 belongs to the root user.

---

## Q3. Difference between chmod and chown?

Answer:

`chmod` changes file permissions.

`chown` changes file ownership.

---

## Q4. How do you run administrative commands as a normal user?

Answer:

Use sudo.

Example:

```bash
sudo systemctl restart nginx
```

---

# Day 2 Summary

Learned commands:

```bash
whoami
id
sudo
chown
chmod
ls -l
```

Concepts:

- Users
- Groups
- UID
- GID
- Root user
- sudo privileges
- File ownership
- Linux permissions
- Azure VM troubleshooting
```

