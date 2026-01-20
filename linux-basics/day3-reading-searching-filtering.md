# Reading, Searching & Filtering Files – Day 3

**Track:** Google Cybersecurity Professional Certificate  
**Focus:** Log analysis mindset using file viewing, searching, and filtering tools  
**Last Updated:** January 12, 2026

---

## Table of Contents
1. [Why Day 3 Matters](#why-day-3-matters)
2. [Safe File Viewing](#safe-file-viewing)
3. [grep - Core Searching Tool](#grep---core-searching-tool)
4. [Error Code Filtering](#error-code-filtering)
5. [Counting Results with wc](#counting-results-with-wc)
6. [Pipes - Combining Commands](#pipes---combining-commands)
7. [Common Mistakes](#common-mistakes)
8. [Day 3 Mental Model](#day-3-mental-model)

---

## Why Day 3 Matters

**The Reality of Log Analysis:**
- **Logs are noisy** - They contain thousands of entries
- **Analysts do not read everything manually** - Impossible to process line by line
- **The goal is to extract signal and ignore noise** - Find what matters

**This forms the foundation of:**
- Log analysis
- Incident response  
- Threat detection
- Security operations

---

## Safe File Viewing

### less - Safe File Viewer

**Command:**
```bash
less [filename]
```

**Explanation:**  
Safely views large files without loading them entirely into memory. Preferred for logs and large datasets because it won't crash your terminal with massive files.

**Navigation Controls:**
- **Arrow keys** - Scroll up/down
- **Space** - Next page
- `/word` - Search for text inside file
- `n` - Next match
- `N` - Previous match
- `q` - Quit viewer

**Example:**
```bash
$ less log.txt
# Opens file in paginated view for safe inspection
```

**Use Case:**  
Viewing large log files (GB+) without consuming system memory.

---

### head - View File Beginning

**Command:**
```bash
head [filename]
head -n [number] [filename]
```

**Explanation:**  
Displays the first lines of a file. By default shows 10 lines. Useful for understanding file structure, headers, and initial entries.

**Examples:**
```bash
$ head log.txt
# Shows first 10 lines

$ head -n 5 log.txt
# Shows first 5 lines
```

**Use Case:**  
Quick preview of file format before processing.

---

### tail - View File End

**Command:**
```bash
tail [filename]
tail -n [number] [filename]
```

**Explanation:**  
Displays the last lines of a file. By default shows 10 lines. Commonly used to inspect the most recent activity in logs.

**Examples:**
```bash
$ tail log.txt
# Shows last 10 lines

$ tail -n 5 log.txt
# Shows last 5 lines

$ tail -f log.txt
# Follows file in real-time (live log monitoring)
```

**Use Case:**  
Monitoring recent events and live log streaming with `-f` flag.

---

## grep - Core Searching Tool

### Basic Search

**Command:**
```bash
grep "pattern" [filename]
```

**Explanation:**  
Searches for matching text inside a file and displays lines containing the match.

**Example:**
```bash
$ grep "admin" log.txt
2024-01-10 10:23:45 admin login successful
2024-01-10 11:45:12 admin accessed /config
```

**Important Rule:**  
`grep` searches **inside files**, not filenames.

---

### Case-Insensitive Search

**Command:**
```bash
grep -i "pattern" [filename]
```

**Explanation:**  
Matches text regardless of letter case (Admin, ADMIN, admin all match).

**Example:**
```bash
$ grep -i "admin" log.txt
2024-01-10 10:23:45 Admin login successful
2024-01-10 11:45:12 ADMIN accessed /config
```

---

### Show Line Numbers

**Command:**
```bash
grep -n "pattern" [filename]
```

**Explanation:**  
Displays line numbers where matches occur, making it easier to locate specific entries.

**Example:**
```bash
$ grep -n "admin" log.txt
42:2024-01-10 10:23:45 admin login successful
108:2024-01-10 11:45:12 admin accessed /config
```

---

### Common Log Analysis Searches

**Security-Focused grep Patterns:**
```bash
grep -i "admin" log.txt           # Administrative activity
grep -n "403" log.txt              # Forbidden access attempts
grep -i "password" log.txt         # Password-related events
grep -i "failed" log.txt           # Failed operations
grep -i "error" log.txt            # Error messages
grep "root" log.txt                # Root user activity
```

---

## Error Code Filtering

**HTTP Status Codes in Security Context:**

HTTP error codes are strong indicators of issues or attacks.

**Common Security-Relevant Codes:**
```bash
grep "403" log.txt   # Forbidden access - unauthorized attempts
grep "404" log.txt   # Missing resources - path enumeration
grep "500" log.txt   # Server-side errors - application crashes
grep "401" log.txt   # Unauthorized - authentication failures
```

**What These Reveal:**
- **403** - Unauthorized access attempts, privilege escalation tries
- **404** - Path/file enumeration, broken links, reconnaissance
- **500** - Application crashes, potential exploitation attempts
- **401** - Authentication failures, brute force attempts

**Example:**
```bash
$ grep "403" web.log
192.168.1.45 - [10/Jan/2024:10:23:45] "GET /admin HTTP/1.1" 403
192.168.1.45 - [10/Jan/2024:10:24:12] "GET /config HTTP/1.1" 403
```

---

## Counting Results with wc

### Count Lines

**Command:**
```bash
wc -l [filename]
```

**Explanation:**  
Counts the number of lines in a file.

**Example:**
```bash
$ wc -l log.txt
1543 log.txt
```

---

### grep + wc - Analysis Pattern

**Command:**
```bash
grep "pattern" file.txt | wc -l
```

**Explanation:**  
Counts how many times a pattern appears in a file. This **moves from searching to analysis**.

**Example:**
```bash
$ grep "500" log.txt | wc -l
23
```

**Interpretation:**  
Server error 500 occurred 23 times - potential application stability issue.

**Real-World Analysis Examples:**
```bash
# Count failed login attempts
grep -i "failed login" auth.log | wc -l

# Count specific IP address occurrences
grep "192.168.1.45" access.log | wc -l

# Count error occurrences in last 24 hours
grep "ERROR" app.log | wc -l
```

---

## Pipes - Combining Commands

### Understanding Pipes

**Syntax:**
```bash
command1 | command2
```

**Explanation:**  
The pipe (`|`) passes the **output** of one command as **input** to another command. This enables command chaining for powerful analysis.

**How It Works:**
```
grep "admin" log.txt  →  [filtered results]  →  wc -l  →  [count]
```

**Example:**
```bash
$ grep "admin" log.txt | wc -l
15
```

**Interpretation:**  
Filters for "admin" entries, then counts them - 15 admin-related events found.

---

### Multi-Stage Piping

**Advanced Example:**
```bash
$ grep "403" access.log | grep "admin" | wc -l
5
```

**Interpretation:**  
- First: Find all 403 errors
- Then: Filter those containing "admin"
- Finally: Count them
- **Result:** 5 unauthorized access attempts to admin resources

---

## Common Mistakes

### ❌ Incorrect: Multiple Patterns as Arguments

**Wrong Approach:**
```bash
grep "admin" "config" "password" log.txt
```

**Why This Fails:**  
`grep` treats "config" and "password" as **filenames**, not search patterns.

---

### ✅ Correct: Search One Pattern at a Time

**Right Approach:**
```bash
grep "admin" log.txt
grep "config" log.txt
grep "password" log.txt
```

**Or Use Pipes for Multiple Filters:**
```bash
grep "admin" log.txt | grep "config"
# Finds lines containing BOTH "admin" AND "config"
```

---

## Day 3 Mental Model

**The Four-Step Log Analysis Process:**

1. **Use `less` to view safely**  
   → Get familiar with log structure without risk

2. **Use `grep` to filter**  
   → Extract relevant entries from noise

3. **Use `wc` to measure**  
   → Quantify findings for analysis

4. **Read errors — don't panic**  
   → Errors are data, not disasters

---

## Quick Reference

### Essential Command Combinations

**View & Search:**
```bash
less log.txt                    # Safe viewing
head -n 20 log.txt             # First 20 lines
tail -n 20 log.txt             # Last 20 lines
tail -f log.txt                # Live monitoring
```

**Filter & Analyze:**
```bash
grep "error" log.txt           # Find errors
grep -i "admin" log.txt        # Case-insensitive search
grep -n "403" log.txt          # Show line numbers
grep "admin" log.txt | wc -l   # Count matches
```

**Multi-Filter Analysis:**
```bash
grep "403" log.txt | grep "admin"              # Both conditions
grep -i "failed" auth.log | wc -l              # Count failures
tail -n 100 log.txt | grep "error"             # Recent errors only
```

---

## Summary

**Day 3 Core Skills:**

| Tool | Purpose | Key Use Case |
|------|---------|--------------|
| `less` | Safe viewing | Review large files |
| `head` | First lines | Check file structure |
| `tail` | Last lines | Recent activity |
| `grep` | Pattern search | Find specific events |
| `grep -i` | Case-insensitive | Flexible matching |
| `grep -n` | Line numbers | Locate entries |
| `wc -l` | Count lines | Quantify results |
| `\|` (pipe) | Chain commands | Complex analysis |

**Analyst Mindset:**  
Don't read everything—**filter, count, analyze**.
# Reading, Searching & Filtering Files – Day 3

**Track:** Google Cybersecurity Professional Certificate  
**Focus:** Log analysis mindset using file viewing, searching, and filtering tools  
**Last Updated:** January 12, 2026

---

## Table of Contents
1. [Why Day 3 Matters](#why-day-3-matters)
2. [Safe File Viewing](#safe-file-viewing)
3. [grep - Core Searching Tool](#grep---core-searching-tool)
4. [Error Code Filtering](#error-code-filtering)
5. [Counting Results with wc](#counting-results-with-wc)
6. [Pipes - Combining Commands](#pipes---combining-commands)
7. [Common Mistakes](#common-mistakes)
8. [Day 3 Mental Model](#day-3-mental-model)

---

## Why Day 3 Matters

**The Reality of Log Analysis:**
- **Logs are noisy** - They contain thousands of entries
- **Analysts do not read everything manually** - Impossible to process line by line
- **The goal is to extract signal and ignore noise** - Find what matters

**This forms the foundation of:**
- Log analysis
- Incident response  
- Threat detection
- Security operations

---

## Safe File Viewing

### less - Safe File Viewer

**Command:**
```bash
less [filename]
```

**Explanation:**  
Safely views large files without loading them entirely into memory. Preferred for logs and large datasets because it won't crash your terminal with massive files.

**Navigation Controls:**
- **Arrow keys** - Scroll up/down
- **Space** - Next page
- `/word` - Search for text inside file
- `n` - Next match
- `N` - Previous match
- `q` - Quit viewer

**Example:**
```bash
$ less log.txt
# Opens file in paginated view for safe inspection
```

**Use Case:**  
Viewing large log files (GB+) without consuming system memory.

---

### head - View File Beginning

**Command:**
```bash
head [filename]
head -n [number] [filename]
```

**Explanation:**  
Displays the first lines of a file. By default shows 10 lines. Useful for understanding file structure, headers, and initial entries.

**Examples:**
```bash
$ head log.txt
# Shows first 10 lines

$ head -n 5 log.txt
# Shows first 5 lines
```

**Use Case:**  
Quick preview of file format before processing.

---

### tail - View File End

**Command:**
```bash
tail [filename]
tail -n [number] [filename]
```

**Explanation:**  
Displays the last lines of a file. By default shows 10 lines. Commonly used to inspect the most recent activity in logs.

**Examples:**
```bash
$ tail log.txt
# Shows last 10 lines

$ tail -n 5 log.txt
# Shows last 5 lines

$ tail -f log.txt
# Follows file in real-time (live log monitoring)
```

**Use Case:**  
Monitoring recent events and live log streaming with `-f` flag.

---

## grep - Core Searching Tool

### Basic Search

**Command:**
```bash
grep "pattern" [filename]
```

**Explanation:**  
Searches for matching text inside a file and displays lines containing the match.

**Example:**
```bash
$ grep "admin" log.txt
2024-01-10 10:23:45 admin login successful
2024-01-10 11:45:12 admin accessed /config
```

**Important Rule:**  
`grep` searches **inside files**, not filenames.

---

### Case-Insensitive Search

**Command:**
```bash
grep -i "pattern" [filename]
```

**Explanation:**  
Matches text regardless of letter case (Admin, ADMIN, admin all match).

**Example:**
```bash
$ grep -i "admin" log.txt
2024-01-10 10:23:45 Admin login successful
2024-01-10 11:45:12 ADMIN accessed /config
```

---

### Show Line Numbers

**Command:**
```bash
grep -n "pattern" [filename]
```

**Explanation:**  
Displays line numbers where matches occur, making it easier to locate specific entries.

**Example:**
```bash
$ grep -n "admin" log.txt
42:2024-01-10 10:23:45 admin login successful
108:2024-01-10 11:45:12 admin accessed /config
```

---

### Common Log Analysis Searches

**Security-Focused grep Patterns:**
```bash
grep -i "admin" log.txt           # Administrative activity
grep -n "403" log.txt              # Forbidden access attempts
grep -i "password" log.txt         # Password-related events
grep -i "failed" log.txt           # Failed operations
grep -i "error" log.txt            # Error messages
grep "root" log.txt                # Root user activity
```

---

## Error Code Filtering

**HTTP Status Codes in Security Context:**

HTTP error codes are strong indicators of issues or attacks.

**Common Security-Relevant Codes:**
```bash
grep "403" log.txt   # Forbidden access - unauthorized attempts
grep "404" log.txt   # Missing resources - path enumeration
grep "500" log.txt   # Server-side errors - application crashes
grep "401" log.txt   # Unauthorized - authentication failures
```

**What These Reveal:**
- **403** - Unauthorized access attempts, privilege escalation tries
- **404** - Path/file enumeration, broken links, reconnaissance
- **500** - Application crashes, potential exploitation attempts
- **401** - Authentication failures, brute force attempts

**Example:**
```bash
$ grep "403" web.log
192.168.1.45 - [10/Jan/2024:10:23:45] "GET /admin HTTP/1.1" 403
192.168.1.45 - [10/Jan/2024:10:24:12] "GET /config HTTP/1.1" 403
```

---

## Counting Results with wc

### Count Lines

**Command:**
```bash
wc -l [filename]
```

**Explanation:**  
Counts the number of lines in a file.

**Example:**
```bash
$ wc -l log.txt
1543 log.txt
```

---

### grep + wc - Analysis Pattern

**Command:**
```bash
grep "pattern" file.txt | wc -l
```

**Explanation:**  
Counts how many times a pattern appears in a file. This **moves from searching to analysis**.

**Example:**
```bash
$ grep "500" log.txt | wc -l
23
```

**Interpretation:**  
Server error 500 occurred 23 times - potential application stability issue.

**Real-World Analysis Examples:**
```bash
# Count failed login attempts
grep -i "failed login" auth.log | wc -l

# Count specific IP address occurrences
grep "192.168.1.45" access.log | wc -l

# Count error occurrences in last 24 hours
grep "ERROR" app.log | wc -l
```

---

## Pipes - Combining Commands

### Understanding Pipes

**Syntax:**
```bash
command1 | command2
```

**Explanation:**  
The pipe (`|`) passes the **output** of one command as **input** to another command. This enables command chaining for powerful analysis.

**How It Works:**
```
grep "admin" log.txt  →  [filtered results]  →  wc -l  →  [count]
```

**Example:**
```bash
$ grep "admin" log.txt | wc -l
15
```

**Interpretation:**  
Filters for "admin" entries, then counts them - 15 admin-related events found.

---

### Multi-Stage Piping

**Advanced Example:**
```bash
$ grep "403" access.log | grep "admin" | wc -l
5
```

**Interpretation:**  
- First: Find all 403 errors
- Then: Filter those containing "admin"
- Finally: Count them
- **Result:** 5 unauthorized access attempts to admin resources

---

## Common Mistakes

### ❌ Incorrect: Multiple Patterns as Arguments

**Wrong Approach:**
```bash
grep "admin" "config" "password" log.txt
```

**Why This Fails:**  
`grep` treats "config" and "password" as **filenames**, not search patterns.

---

### ✅ Correct: Search One Pattern at a Time

**Right Approach:**
```bash
grep "admin" log.txt
grep "config" log.txt
grep "password" log.txt
```

**Or Use Pipes for Multiple Filters:**
```bash
grep "admin" log.txt | grep "config"
# Finds lines containing BOTH "admin" AND "config"
```

---

## Day 3 Mental Model

**The Four-Step Log Analysis Process:**

1. **Use `less` to view safely**  
   → Get familiar with log structure without risk

2. **Use `grep` to filter**  
   → Extract relevant entries from noise

3. **Use `wc` to measure**  
   → Quantify findings for analysis

4. **Read errors — don't panic**  
   → Errors are data, not disasters

---

## Quick Reference

### Essential Command Combinations

**View & Search:**
```bash
less log.txt                    # Safe viewing
head -n 20 log.txt             # First 20 lines
tail -n 20 log.txt             # Last 20 lines
tail -f log.txt                # Live monitoring
```

**Filter & Analyze:**
```bash
grep "error" log.txt           # Find errors
grep -i "admin" log.txt        # Case-insensitive search
grep -n "403" log.txt          # Show line numbers
grep "admin" log.txt | wc -l   # Count matches
```

**Multi-Filter Analysis:**
```bash
grep "403" log.txt | grep "admin"              # Both conditions
grep -i "failed" auth.log | wc -l              # Count failures
tail -n 100 log.txt | grep "error"             # Recent errors only
```

---

## Summary

**Day 3 Core Skills:**

| Tool | Purpose | Key Use Case |
|------|---------|--------------|
| `less` | Safe viewing | Review large files |
| `head` | First lines | Check file structure |
| `tail` | Last lines | Recent activity |
| `grep` | Pattern search | Find specific events |
| `grep -i` | Case-insensitive | Flexible matching |
| `grep -n` | Line numbers | Locate entries |
| `wc -l` | Count lines | Quantify results |
| `\|` (pipe) | Chain commands | Complex analysis |

**Analyst Mindset:**  
Don't read everything—**filter, count, analyze**.
