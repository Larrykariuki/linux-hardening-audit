## Linux users, Processes and persistence

### 1. Introduction
- This document records my practical journey of learning and investigating linux user accounts, file permissions, running processes,
authentication records and system services.
- The objective of this journey is to understand how Linux manages users and processes, identify potentially suspicious activity, and recognize the security risks that may require any further investigations

### 2.Linux user accounts
- Linux uses user accounts to control access to system resources the commands used  are `cat/etc/passwd, id, whoami`

### Lessons learned
`/etc/paasswd` contains user account information

```
UID identifies a user account
gid identifies a primary group
the x field indicates that password information is stored seperately, commonly in /etc/shadow
UID 0 belongs to the root account
```

- security lesson: Unfamiliar accounts should be investigated to establish their purpose and legitimacy


### 3. Linux Password security 

- The `/etc/shadow` file stores password-related account information and is protected because of the sensitive information it contains
- the command used is `sudo ls -l /etc/shadow`
- the observation was that it displayed the permissions -rw-r----- 1 root shadow which indicates that the owner had read/write permissions, the group had read
  write permissions and the other users had no permissions
- The security lesson is protecting the `/etc/shadow` helps prevent unauthorised access to password information

4. File Permissions
- Linux permissions determine who can read, write or execute files
example 
```
-rw-r-----
the owner :read and write
group: read
others: no permissions
```
- useful commands:
```
ls -l
stat filename
```
- My security lesson is that incorrect permissions can expose sensitive files or allow unauthorized modification in the system and the organization

### 5. Process investigation
- A process is a running program

- Useful commands:
```
ps aux
ps -ef
pstree
```

- important terms
```
PID: Process ID
PPID: Parent process ID
USER: Account running the process
```
- The security lesson is that an unfamiliar process, particularly running as root,should be investigated rather than automatically trusted or deleted 
- The command shows the command that a user is permitted to run through sudo
`sudo -l`
- Unnecessarily broad sudo permisions can create privilege-escalation risks in the system and the company 

### 7. Login and Authentication records
- The commands include
```
last
lastlog
```
- Authentication logs can also be reveiwed using
``sudo journalctl``

- Repeated failed login attempts, unfamiliar login activity and unexpected succesfful authentication deserves investigation

### 8. Scheduled tasks and persistence
cron allows commands to run automatically on a schedule
Example 
``****root/path/to/script``
This represent a command that is scheduled to run every minute as root

An unexpected scheduled tasks may indicate unauthorised persistence. Their origin and purpose should be verified

### 9. Systemd services
systemd manages services and other system processes
the useful commands include
```
systemctl status service-name
systemctl list-units --type=service
systemctl cat service-name
```

- The important concepts worth considering are:
```
enabled: Configured to start automatically through its associated startup targets
active: currently running
user=root: service runs with root privilleges
Restart=always: systemd is configured to restart the service when it stops
```
- An unfamilliar service running as root, particularly from an unusual location such as /tmp, requires carefull investigation

### 10. My Conclusion

- The learning exercise has strenghened my own understanding of linux account management, file permisions, process relationships, authentication records,
scheduled tasks and system services

- These fundamentals are important for Linux system administration and security operations centre investigations
My furthure investigations will build on these concepts using practical evidence and documented findings


