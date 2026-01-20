# Week 1 – Day 2: Linux Permissions, Root, and Directory Trust

This document captures everything covered today. It is meant to be read slowly and revisited multiple times. The goal is not to memorize commands, but to understand **how Linux enforces trust** and **how attackers abuse that trust**.

---

## 1. How Linux Thinks: Identity Before Permissions

In Linux, nothing starts with a command or a file. Everything starts with a **process**. Whenever you try to read, write, or execute anything, the Linux kernel first identifies *which process* is making the request. Every process carries an identity, defined primarily by a **User ID (UID)** and **Group ID (GID)**.

This identity is inherited from the user who launched the process. Linux does not care about usernames like `pranav` or `root` internally. It only cares about numbers. The most important of these numbers is **UID 0**.

UID 0 represents **root**.

---

## 2. What Root Really Is (and Why It Exists)

Root is not special because of its name. Root is special because the Linux kernel is explicitly designed to **skip permission checks** for processes running as UID 0. When a process runs as root, Linux does not ask whether it *should* be allowed to perform an action. It assumes that the action is legitimate.

This design exists because a system must always have an ultimate authority capable of overriding safety mechanisms for administration, recovery, and maintenance. Linux does not protect root from mistakes. That is intentional.

Because of this, root can read any file, modify any configuration, kill any process, load kernel modules, and even delete the operating system itself. There are no technical guardrails once permission checks are bypassed.

Example (permissions are ignored for root):
```bash
chmod 000 secret.txt
cat secret.txt          # Permission denied
sudo cat secret.txt     # Works
```

---

## 3. How Linux Checks Permissions (The Exact Order)

When a process is **not root**, Linux performs permission checks in a strict and non-negotiable order:

1. Linux compares the process UID with the file owner UID.
2. If they match, only **owner permissions** are evaluated.
3. If they do not match, Linux compares the process GID with the file group.
4. If that matches, only **group permissions** are evaluated.
5. If neither match, **others permissions** are evaluated.

Linux stops checking as soon as a match is found. It does not combine permissions from multiple categories.

Example:
```bash
-rw-r----- 1 root dev file.txt
```
A user in the `dev` group can read the file. A random user cannot, even if owner permissions are more permissive.

---

## 4. Files vs Directories: Why Permissions Mean Different Things

A directory is not a container. It is a special file that maps names to inodes. Because of this, permissions behave differently.

For **files**:
- Read (`r`) means reading contents
- Write (`w`) means modifying contents
- Execute (`x`) means running the file as a program

For **directories**:
- Read (`r`) means listing filenames
- Write (`w`) means creating or deleting entries
- Execute (`x`) means entering the directory and accessing its contents

Example:
```bash
chmod 600 dir
ls dir     # Works
cd dir     # Permission denied
```

This distinction is critical for both attackers and defenders.

---

## 5. Why Execute Permission on Directories Is So Important

Without execute permission on a directory, a process cannot access files inside it, even if it knows their names. This is why directory permissions often act as **security boundaries**.

Attackers frequently exploit misconfigured directory permissions because directories control **paths of trust**. If an attacker can influence what exists inside a directory that privileged processes rely on, they can influence privileged behavior.

---

## 6. Scripts Are Just Text Files (Until They Aren’t)

A shell script is nothing more than a text file containing commands. It becomes a program only when execute permission is granted.

Creating a script:
```bash
echo -e '#!/bin/bash\necho "Trusted script running"' > trusted.sh
chmod +x trusted.sh
./trusted.sh
```

The first line (`#!/bin/bash`) is the **shebang**. It does not grant permissions. It only tells Linux which interpreter to use *after execution is already allowed*.

---

## 7. Why Changing Script Contents Is More Dangerous Than Changing Permissions

Permissions control **whether** a file can be executed. The contents of a script control **what actually happens** when it is executed.

If an attacker can modify the contents of a script that is later executed by root or a root-owned service, the attacker gains indirect control over root. The attacker does not need to become root. Root unknowingly executes attacker-controlled instructions.

Example:
```bash
echo -e '#!/bin/bash\nid' > trusted.sh
chmod +x trusted.sh
./trusted.sh
```

If root executes this script, the commands inside run with root privileges.

---

## 8. Why Writable Directories Owned by Root Are Critical Risks

Directories themselves are never executed. Files inside them are. A writable directory allows an attacker to create, replace, or modify files. If that directory is used by root—such as being in root’s PATH, used by cron jobs, or referenced by services—then root may later execute attacker-modified files.

The attacker does not exploit root directly. Instead, they exploit **root’s trust in the filesystem**.

This is why writable directories used by privileged processes are treated as high-severity vulnerabilities.

---

## 9. The Core Security Principle (Lock This In)

Attackers do not try to run code as root.

They try to make **root run their code**.

That single principle explains most Linux privilege escalation techniques.

---

## 10. What You Should Be Able to Explain After Today

By the end of today, you should clearly understand:
- Why root (UID 0) bypasses permission checks
- How Linux evaluates permissions step by step
- Why directory permissions are more dangerous than file permissions
- Why writable scripts used by root are critical vulnerabilities
- Why script contents matter more than execute permission

This foundation is mandatory for understanding real-world Linux exploitation and SOC investigations.

---

**Next topic:** Week 1 Day 3 — Processes, services, and logs (where attackers leave traces and SOC analysts hunt).

