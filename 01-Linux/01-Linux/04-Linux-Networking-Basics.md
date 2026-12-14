Networking is one of the most important skills for a Cloud Engineer.

Most production incidents are related to:
- Connectivity issues
- Port blocking
- DNS failures
- Application unreachable
- SSH failures
- Routing problems
A Cloud Engineer should know how to troubleshoot from:
Application
     |
     |
Port
     |
     |
Network
     |
     |
IP Address
     |
     |
DNS

1. Understanding IP Address
What is an IP Address?
An IP address identifies a machine on a network.

Example:
Azure Linux VM

Private IP:
10.0.1.5

Public IP:
20.xx.xx.xx

Think of IP address as:
The location/address of a server.

Private IP vs Public IP
Private IP
Used inside internal networks.

Example:
10.0.1.5

Communication:
VM → Database VM

inside Azure VNet.
Public IP
Used for internet access.

Example:
20.50.100.10

Example:
Laptop → Azure VM

2. Checking IP Address
Command
Linux:
ip addr

Purpose:

Shows:
- Network interfaces
- IP addresses
- Interface status
Example:
eth0:

inet 10.0.1.5/24

Meaning:
Interface:
eth0

IP:
10.0.1.5

macOS Note
On Mac:
ifconfig

is commonly used.

Azure Linux VMs use:
ip addr

Azure Scenario 1
Issue:
Azure VM cannot communicate with another VM.

First check:
ip addr

Verify:
- NIC exists
- IP assigned
- Interface is active
3. Routing
What is Routing?
Routing decides:
Where should network traffic go?

Linux uses a routing table.
Command
ip route

Example:
default via 10.0.1.1 dev eth0

10.0.1.0/24 dev eth0

Understanding Output
Default Route
default via 10.0.1.1

Means:

Unknown traffic goes through:
Gateway:
10.0.1.1

Network Route
10.0.1.0/24 dev eth0

Means:

Local network communication happens through:
eth0

Azure Scenario 2
Issue:
Azure VM cannot access internet.

Check:
ip route

Problem:
No default route

Root cause:

VM does not know where to send external traffic.
4. Testing Connectivity Using ping
Command
ping <destination>

Example:
ping 10.0.2.5

Purpose:

Checks:
- Network reachability
- Basic connectivity
Successful output:
64 bytes from 10.0.2.5

Means:

✅ Destination reachable
Failure:
Destination Host Unreachable

Possible causes:
- Network issue
- Firewall
- NSG rule
- VM stopped
Important Interview Point
ping only checks network connectivity.

It does not check:
- Application status
- Port availability
Example:
ping successful

but

website not opening

Possible reason:

Port 80 blocked.
5. curl Command
Purpose
curl tests application connectivity.

Used for:
- HTTP testing
- API testing
- Web service validation
Command:
curl http://server-ip

Example:
curl http://10.0.1.5

Output:
Welcome to nginx

Means:

✅ Network works
✅ Port works
✅ Application responds  
curl Options
Check Headers
curl -I https://google.com

Example:
HTTP/2 200

Test API
curl https://api.company.com/health

Response:
{
"status":"healthy"
}

ping vs curl
Command	Checks
ping	Server connectivity
curl	Application response


Azure Scenario 3
Problem:
API is not working.

Test:
ping api.company.com

Success:

Network okay.

Next:
curl https://api.company.com/health

Find application issue.
6. SSH Remote Access
What is SSH?
SSH = Secure Shell

Used to connect securely to Linux servers.
Syntax:
ssh username@server-ip

Example:
ssh azureuser@20.10.20.30

After login:

Before:
local-machine$

After:
azureuser@linux-vm$

SSH with Private Key
Azure commonly uses keys.

Command:
ssh -i mykey.pem azureuser@vm-ip

Permission:
chmod 400 mykey.pem

Common SSH Problems
Connection refused
Error:
Connection refused

Possible causes:
- SSH service stopped
- Port 22 blocked
Check:
systemctl status sshd

Permission denied
Error:
Permission denied (publickey)

Causes:
- Wrong key
- Wrong username
- Wrong permissions
Fix:
chmod 400 key.pem

Azure Scenario 4
Issue:
Cannot connect to Linux VM.

Troubleshooting:

Check:
1. Public IP
2. NSG rule
3. Port 22
4. SSH service
5. Key permissions
7. Checking Ports Using ss
What is a Port?
A port is a communication endpoint.

Examples:
Port	Service
22	SSH
80	HTTP
443	HTTPS
8080	Application
1433	SQL Server


Command
ss -tulnp

Meaning:
Option	Meaning
-t	TCP
-u	UDP
-l	Listening
-n	Numeric
-p	Process


Example:
LISTEN 0.0.0.0:80 nginx

LISTEN 0.0.0.0:22 sshd

Azure Scenario 5
Issue:
Application running but users cannot connect.

Check:
ss -tulnp

Find:
127.0.0.1:8080

Problem:

Application listens only locally.

Need:
0.0.0.0:8080

8. netstat Command
Older Linux systems use:
netstat -tulnp

Shows:
- Listening ports
- Connections
- Processes
Modern replacement:
ss

Interview answer:
"I use ss in modern Linux, but I am familiar with netstat in legacy environments."

9. DNS Basics
What is DNS?
DNS converts names into IP addresses.

Example:
google.com
      |
      |
142.x.x.x

Like:
Name → Phone Number

nslookup Command
Purpose
Check DNS resolution.

Command:
nslookup hostname

Example:
nslookup google.com

Output:
Address:
142.250.x.x

Azure Scenario 6
Issue:

Application cannot connect using hostname.

Works:
curl http://10.0.1.5

Fails:
curl http://app.company.com

Check:
nslookup app.company.com

Problem:

DNS resolution failure.
10. dig Command
Purpose
Detailed DNS troubleshooting.

Command:
dig hostname

Example:
dig google.com

Provides:
- DNS server
- Records
- Response time
- IP information
Difference:
Command	Usage
nslookup	Quick DNS check
dig	Detailed DNS analysis


11. wget Command
Purpose
Download files.

Syntax:
wget URL

Example:
wget https://server/app.tar.gz

Useful options:
Custom filename
wget -O app.tar.gz URL

Resume download
wget -c URL

curl vs wget
curl	wget
API testing	File downloads
HTTP response	Large files
Health checks	Software packages


Complete Azure Network Troubleshooting Flow
Scenario:
Users cannot access application hosted on Azure Linux VM.

Follow:
1. Check IP
ip addr

↓
2. Check routing
ip route

↓
3. Test connectivity
ping server-ip

↓
4. Check listening ports
ss -tulnp

↓
5. Test application
curl http://server-ip

↓
6. Check DNS
nslookup hostname

Interview Questions
Q1. How do you check Linux IP address?
Answer:
ip addr

Q2. How do you check routing table?
Answer:
ip route

Q3. Ping works but application fails. What next?
Answer:

Check application port:
ss -tulnp

Then:
curl URL

Q4. How do you test DNS?
Answer:
nslookup hostname

or
dig hostname

Q5. How do you connect to Azure Linux VM?
Answer:
ssh username@ip-address

Q6. Difference between ping and curl?
Answer:

ping checks network reachability.

curl checks application/service response.