Linux Processes, Services & Troubleshooting
1. Linux Processes
What is a Process?
A process is a running instance of a program.

Examples:
Application	Process
Web Server	nginx
Database	mysql
Java Application	java
Container Runtime	docker


Whenever a program starts, Linux creates a process and assigns a unique:
PID (Process ID)

Example:
PID     Process
1001    nginx
1050    java
1100    sshd

Process Identification
Command: ps
Purpose
ps displays currently running processes.

Command:
ps

Example:
PID     TTY        TIME       CMD

4063    ttys000    0:00.37    zsh

Explanation:
Field	Meaning
PID	Process ID
TTY	Terminal
TIME	CPU time used
CMD	Command/process name


View All Processes
Command:
ps -ef

Example:
UID   PID   PPID   CMD

root   1     0     systemd
root  500     1    sshd
user 1000   500    java

Understanding Columns
UID
Process owner.

Example:
root
azureuser
appuser

PID
Unique process identifier.

Example:
PID 4521

Used to manage the process.
PPID
Parent Process ID.

Shows which process started another process.

Example:
PID     PPID     PROCESS

500       1      nginx
501     500      nginx-worker

Relationship:
systemd
   |
   |
 nginx master
   |
   |
 nginx worker

Finding a Specific Process
Command:
ps -ef | grep nginx

Meaning:
ps -ef
      |
      ↓
Show all processes

grep nginx
      |
      ↓
Filter nginx only

Example output:
root   1001   nginx
www    1002   nginx worker

Production Scenario 1
Issue:
Website is not loading.

Investigation:
Check nginx process:
ps -ef | grep nginx

If output shows:
nginx process running

Next check:
systemctl status nginx

If output only shows:
grep nginx

It means:
Nginx is not running.

Real Interview Question
Q:
Difference between ps and ps -ef?
Answer:
ps shows processes related to the current terminal.

ps -ef shows all processes running on the system with detailed information.
2. Monitoring Processes Using top
Command:
top

Purpose:

Shows real-time system activity.

Used for:
- CPU troubleshooting
- Memory troubleshooting
- Finding high resource-consuming processes
Example:
PID    USER       CPU     MEM      COMMAND

4521   java       95%     40%      java
2200   nginx       5%      2%      nginx

Important Columns
Column	Meaning
PID	Process ID
USER	Process owner
CPU	CPU usage
MEM	Memory usage
COMMAND	Application name


Production Scenario 2
Alert:
Azure VM CPU utilization is 95%

Engineer checks:
top

Finds:
java process consuming 98% CPU

Next:
ps -ef | grep java

Then:
journalctl -u application

Find root cause.
3. Killing Processes
Command:
kill PID

Example:
kill 4521

Sends a graceful termination signal.
Force Kill
kill -9 PID

Example:
kill -9 4521

Immediately stops the process.
Best Practice
Always try:
kill PID

before:
kill -9 PID

because force kill may cause:
- Data loss
- Corruption
- Incomplete cleanup
Production Scenario 3
Application is frozen.

Steps:

Find process:
ps -ef | grep java

Find PID:
4521

Stop:
kill 4521

If not stopping:
kill -9 4521

4. Linux Services
Process vs Service
Process
Running program.

Example:
java process
nginx process

Checked using:
ps
top

Service
A background application managed by Linux.

Examples:
nginx.service
docker.service
ssh.service

Managed using:
systemctl

systemctl Commands
Check Status
systemctl status nginx

Example:
Active: active (running)

Start Service
sudo systemctl start nginx

Stop Service
sudo systemctl stop nginx

Restart Service
sudo systemctl restart nginx

Used after configuration changes.
Enable Service
sudo systemctl enable nginx

Starts service automatically after reboot.
Production Scenario 4
Problem:
Website is down after server reboot.

Check:
systemctl status nginx

Output:
inactive

Fix:
sudo systemctl enable nginx

sudo systemctl start nginx

Linux Logs & Troubleshooting
5. journalctl
Purpose
View system and service logs.

Command:
journalctl

Service Logs
Example:
journalctl -u nginx

Shows nginx logs only.
Follow Logs Live
journalctl -u nginx -f

Similar to:
tail -f

Production Scenario 5
Issue:
Service failed to start.

Steps:

Check:
systemctl status nginx

Shows:
failed

Then:
journalctl -u nginx

Find:
Configuration error

Fix configuration.

Restart:
systemctl restart nginx

6. tail Command
Purpose
View last lines of a file.

Command:
tail application.log

Default:

Shows last 10 lines.
Follow Logs Live
Command:
tail -f application.log

Used during:
- Deployment
- Troubleshooting
- Monitoring applications
Production Scenario 6
Developer deploys new code.

You monitor:
tail -f application.log

You see:
Database connection failed

Now investigation starts.
7. grep Command
Purpose
Search text inside files.

Example:
grep ERROR application.log

Output:
ERROR Database connection failed

Ignore Case
grep -i error application.log

Matches:
ERROR
Error
error

Count Matches
grep -c ERROR application.log

Production Scenario 7
Large log file:
5GB application.log

Find errors:
grep ERROR application.log

No need to read the whole file.
8. less Command
Purpose
Read large files safely.

Command:
less application.log

Useful for:
- Large logs
- Searching
- Scrolling
Shortcuts:
Key	Action
Space	Next page
b	Previous page
/error	Search
q	Quit


Production Scenario 8
Log file:
20GB application.log

Use:
less application.log

Search:
/failed

9. find Command
Purpose
Search files and directories.
Find file:
find /var/log -name nginx.log

Find all logs:
find /var/log -name "*.log"

Find large files:
find / -size +1G

Production Scenario 9
Azure VM disk full:

Alert:
Disk usage 95%

Find large files:
find / -size +1G

Output:
/var/log/application.log

Root cause identified.
Complete Production Troubleshooting Flow
Scenario:
Application is down.

Follow:
1. Check process

ps -ef | grep application


2. Check service

systemctl status application


3. Check logs

journalctl -u application


4. Monitor live logs

tail -f application.log


5. Search errors

grep ERROR application.log


6. Find disk issues

find / -size +1G


7. Restart service

systemctl restart application

Interview Quick Revision
Q1. How do you check running processes?
Answer:
ps -ef

Q2. How do you monitor CPU usage?
Answer:
top

Q3. How do you stop a process?
Answer:
kill PID

Q4. How do you check service status?
Answer:
systemctl status service_name

Q5. How do you check service logs?
Answer:
journalctl -u service_name

Q6. How do you watch logs live?
Answer:
tail -f logfile

Q7. How do you search errors?
Answer:
grep ERROR logfile

Q8. How do you find large files?
Answer:
find / -size +1G

