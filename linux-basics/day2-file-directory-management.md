# Linux File & Directory Management – Day 2

**Track:** Google Cybersecurity Professional Certificate  
**Focus:** Directory navigation, file/folder creation, copying, moving, and deletion  
**Last Updated:** January 12, 2026

---

## Table of Contents

1. [Directory Control](#directory-control)
2. [Navigating Directories](#navigating-directories)
3. [File & Folder Creation](#file--folder-creation)
4. [Copying Files and Directories](#copying-files-and-directories)
5. [Moving and Renaming](#moving-and-renaming)
6. [Deleting Files and Directories](#deleting-files-and-directories)
7. [Safety Guidelines](#safety-guidelines)

---

## Directory Control

### pwd - Print Working Directory

**Command:**

```bash
pwd
```

**Explanation:**  
Displays the absolute path of the current working directory. This command should always be used to verify your location before performing file operations.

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
Lists files and directories in the current directory.

**Example:**

```bash
$ ls
Desktop  Documents  Downloads
```

---

### ls -l - Detailed Directory Listing

**Command:**

```bash
ls -l
```

**Explanation:**  
Displays detailed file and directory information including permissions, ownership, size, and modification time.

**Output Format:**

```
[permissions] [links] [owner] [group] [size] [date] [name]
```

**Example:**

```bash
$ ls -l
drwxr-xr-x 2 kali kali 4096 Jan 11 test_folder
-rw-r--r-- 1 kali kali  120 Jan 11 notes.txt
```

---

## Navigating Directories

### cd - Change Directory

**Command:**

```bash
cd [path]
```

**Explanation:**  
Changes the current working directory. Supports both relative and absolute paths.

**Common Usage Patterns:**

```bash
cd folder              # relative path
cd /full/path          # absolute path
cd ..                  # move one directory up
cd ~                   # move to home directory
cd -                   # return to previous directory
```

**Important Rules:**

- **Absolute paths always work** - They start with `/` and are valid from any location
- **Relative paths depend on current directory** - They work relative to your current location

**Example:**

```bash
$ pwd
/home/kali
$ cd Documents
$ pwd
/home/kali/Documents
$ cd ..
$ pwd
/home/kali
```

---

## File & Folder Creation

### touch - Create Empty Files

**Command:**

```bash
touch [filename]
```

**Explanation:**  
Creates an empty file if it does not exist, or updates the timestamp of an existing file.

**Example:**

```bash
$ touch file.txt
$ ls
file.txt
```

---

### mkdir - Create Directories

**Command:**

```bash
mkdir [directory_name]
```

**Explanation:**  
Creates a new directory (folder).

**Example:**

```bash
$ mkdir test_folder
$ ls
test_folder
```

**Useful Option:**

```bash
mkdir -p path/to/nested/folder    # Creates parent directories if they don't exist
```

---

## Copying Files and Directories

### cp - Copy Files

**Command:**

```bash
cp [source] [destination]
```

**Explanation:**  
Creates a duplicate copy of a file.

**Example:**

```bash
$ cp a.txt b.txt
$ ls
a.txt  b.txt
```

---

### cp -r - Copy Directories Recursively

**Command:**

```bash
cp -r [source_folder] [destination_folder]
```

**Explanation:**  
Recursively copies a directory and all its contents.

**Important Rule:**

- **Directories require the `-r` flag** - Without it, the command fails
- The `-r` flag stands for "recursive" and ensures all subdirectories and files are copied

**Example:**

```bash
$ cp -r folder1 folder2
$ ls
folder1  folder2
```

---

## Moving and Renaming

### mv - Move and Rename Files/Directories

**Command:**

```bash
mv [source] [destination]
```

**Explanation:**  
Used to move files/directories or rename them. The behavior depends on the target path:

- If destination is a filename → renames the file
- If destination is a directory → moves the file into that directory

**Examples:**

```bash
# Rename a file
$ mv old.txt new.txt

# Move a file to another directory
$ mv file.txt folder/

# Move and rename simultaneously
$ mv old_name.txt /path/to/new_name.txt
```

---

## Deleting Files and Directories

### rm - Remove Files

**Command:**

```bash
rm [filename]
```

**Explanation:**  
Deletes a file **permanently**. Linux does not have a recoverable trash/recycle bin for rm.

**Example:**

```bash
$ rm file.txt
$ ls
# file.txt is gone
```

---

### rm -r - Remove Directories Recursively

**Command:**

```bash
rm -r [directory_name]
```

**Explanation:**  
Recursively deletes a directory **and all its contents** permanently.

**Important Warning:**

- This command is **irreversible** - Data cannot be recovered
- Use with extreme caution

**Example:**

```bash
$ rm -r folder
$ ls
# folder is gone along with all files inside
```

---

## Safety Guidelines

### ⚠️ CRITICAL: Before Deleting Anything

**Always follow this safety protocol:**

1. **Check your current location:**

```bash
pwd
```

2. **List the contents:**

```bash
ls -l
```

3. **Verify the target** - Make absolutely sure you're deleting the right files/folders

4. **Only then delete:**

```bash
rm [filename]
# or
rm -r [directory]
```

**Why This Matters:**

- There is **no undo** in Linux for `rm` commands
- Accidental deletion of system directories can break your system
- Always err on the side of caution

---

## Summary Table

| Task                 | Command | Flags | Use Case                    |
| -------------------- | ------- | ----- | --------------------------- |
| **View location**    | pwd     | -     | Verify current directory    |
| **List files**       | ls      | -l    | See detailed file info      |
| **Change directory** | cd      | -     | Navigate to another folder  |
| **Create file**      | touch   | -     | Make empty file             |
| **Create folder**    | mkdir   | -p    | Create directories          |
| **Copy file**        | cp      | -     | Duplicate single file       |
| **Copy folder**      | cp      | -r    | Duplicate entire directory  |
| **Move/rename**      | mv      | -     | Move or rename files        |
| **Delete file**      | rm      | -     | Remove single file          |
| **Delete folder**    | rm      | -r    | Remove directory + contents |

---

## Quick Reference

**Safe File Operations Workflow:**

```bash
pwd              # Where am I?
ls -l            # What's here?
cp file.txt backup.txt    # Make a backup first
# ... work with files ...
pwd              # Confirm location
ls -l            # Verify what's here
rm old_file.txt  # Delete with confidence
```
