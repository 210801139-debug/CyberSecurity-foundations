# Linux Fundamentals – Day 1

**Track:** Kali Linux  
**Focus:** Linux CLI basics, file permissions, processes, and networking  
**Last Updated:** January 12, 2026

---

## Table of Contents

1. [Directory Navigation](#directory-navigation)
2. [File Management](#file-management)
3. [File Permissions & User Context](#file-permissions--user-context)
4. [Process Monitoring](#process-monitoring)
5. [Networking Utilities](#networking-utilities)

---

## Directory Navigation

### pwd - Print Working Directory

**Command:**

```bash
pwd
```

**Explanation:**  
Displays the absolute path of the current working directory of the active shell session. This defines the execution context for relative paths and file operations.

**Example:**

```bash
$ pwd
/home/kali
```

---

### ls - List Directory Contents

**Command:**

```bash
ls
```

**Explanation:**  
Lists files and directories in the current working directory.

**Example:**

```bash
$ ls
Desktop  Documents  Downloads
```

---

### ls -l - Detailed List

**Command:**

```bash
ls -l
```

**Explanation:**  
Displays detailed file information including file type, permissions, owner, group, size, and last modified time.

**Output Format:**

```
[permissions] [links] [owner] [group] [size] [date] [name]
```

**Example:**

```bash
$ ls -l
-rw-r--r-- 1 kali kali 1024 Jan 10 notes.txt
drwxr-xr-x 2 kali kali 4096 Jan 10 scripts
```

---

### cd - Change Directory

**Command:**

```bash
cd [directory]
```

**Explanation:**  
Changes the current working directory to the specified location.

**Example:**

```bash
$ cd Documents
$ pwd
/home/kali/Documents
```

---

## File Management

### touch - Create or Update Files

**Command:**

```bash
touch [filename]
```

**Explanation:**  
Creates an empty file if it does not exist, or updates the timestamp of an existing file.

**Example:**

```bash
$ touch test.txt
$ ls
test.txt
```

---

### nano - Text Editor

**Command:**

```bash
nano [filename]
```

**Explanation:**  
Opens a file in the Nano text editor for editing. Nano is beginner-friendly with on-screen command hints.

**Example:**

```bash
$ nano test.txt
```

**Common Nano Commands:**

- `Ctrl+X` - Exit editor
- `Ctrl+O` - Save file
- `Ctrl+W` - Search text

---

### cat - Display File Contents

**Command:**

```bash
cat [filename]
```

**Explanation:**  
Displays the contents of a file to standard output without opening an editor.

**Example:**

```bash
$ cat test.txt
Hello Linux
```

---

## File Permissions & User Context

### chmod - Change File Permissions

**Command:**

```bash
chmod [permissions] [filename]
```

**Explanation:**  
Modifies file permissions. Permissions are set using three digits (owner, group, others) where:

- 4 = read
- 2 = write
- 1 = execute

**Example:**

```bash
$ chmod 600 credentials.txt
$ ls -l credentials.txt
-rw------- 1 kali kali credentials.txt
```

**Common Permission Values:**

- `644` - Owner: read/write, Group/Others: read only
- `755` - Owner: all permissions, Group/Others: read/execute
- `600` - Owner: read/write only, Group/Others: no access

---

### whoami - Display Current User

**Command:**

```bash
whoami
```

**Explanation:**  
Displays the effective user associated with the current shell session.

**Example:**

```bash
$ whoami
kali
```

---

## Process Monitoring

### ps aux - List All Processes

**Command:**

```bash
ps aux
```

**Explanation:**  
Displays all running processes with their PID, user, CPU usage, and memory usage. Essential for process management and troubleshooting.

**Output Fields:**

- `USER` - Process owner
- `PID` - Process ID
- `%CPU` - CPU usage percentage
- `%MEM` - Memory usage percentage
- `COMMAND` - Command that started the process

**Example:**

```bash
$ ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY STAT START TIME COMMAND
root         1  0.0  0.3  10356  1540 ?   Ss   Jan10 0:01 /sbin/init
kali       500  0.1  0.5  21460  2140 ?   Ss   Jan10 0:02 /bin/bash
```

---

### top - Real-time Process Monitor

**Command:**

```bash
top
```

**Explanation:**  
Displays real-time system performance and process information with a continuously updating display.

**Example:**

```bash
$ top
```

**Key Information Displayed:**

- System load average
- CPU usage summary
- Memory (RAM) usage
- List of processes sorted by resource usage

**Common Top Commands:**

- `q` - Quit
- `k` - Kill a process
- `M` - Sort by memory usage
- `P` - Sort by CPU usage

---

## Networking Utilities

### ip a - Display Network Interfaces

**Command:**

```bash
ip a
```

**Explanation:**  
Displays all network interfaces and assigned IPv4/IPv6 addresses on your system.

**Example:**

```bash
$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536
    inet 127.0.0.1/8 scope host lo
    inet6 ::1/128 scope host

2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    inet 192.168.1.100/24 brd 192.168.1.255 scope global eth0
    inet6 fe80::a00:27ff:fe4e:66a1/64 scope link
```

---

### ip route - Display Routing Table

**Command:**

```bash
ip route
```

**Explanation:**  
Displays the system routing table, showing how network traffic is directed to different destinations.

**Example:**

```bash
$ ip route
default via 192.168.1.1 dev eth0 proto dhcp
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.100
```

**Key Fields:**

- `default` - Default route (gateway)
- `via` - Next hop IP address
- `dev` - Network device to use
- `proto` - How the route was configured

---

### ping - Test Network Connectivity

**Command:**

```bash
ping [hostname/IP address]
```

**Explanation:**  
Tests network connectivity to a remote host using ICMP echo requests. Verifies reachability and measures round-trip time.

**Example:**

```bash
$ ping google.com
PING google.com (142.250.185.46) 56(84) bytes of data.
64 bytes from 142.250.185.46: icmp_seq=1 ttl=119 time=25.3 ms
64 bytes from 142.250.185.46: icmp_seq=2 ttl=119 time=24.8 ms
```

**Common Options:**

- `ping -c 4` - Send 4 packets and stop (useful on Windows-style systems)
- `ping -i 2` - Wait 2 seconds between packets

---

## Summary

These 15 fundamental commands form the backbone of Linux command-line work:

| Category            | Commands             |
| ------------------- | -------------------- |
| **Navigation**      | pwd, ls, ls -l, cd   |
| **File Management** | touch, nano, cat     |
| **Permissions**     | chmod, whoami        |
| **Processes**       | ps aux, top          |
| **Networking**      | ip a, ip route, ping |

Mastering these commands is essential for cybersecurity work, system administration, and general Linux proficiency.
