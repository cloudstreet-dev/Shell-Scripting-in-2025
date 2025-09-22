# Chapter 2: POSIX Basics - The Universal Language

> "Write once, run anywhere" - Java's marketing team, who clearly never tried shell scripting

Welcome to POSIX, the Switzerland of shell scripting - neutral, reliable, and slightly boring. POSIX (Portable Operating System Interface) is the standard that ensures your shell scripts work on everything from Alpine Linux containers to AIX servers that haven't been rebooted since Y2K.

## What the Hell is POSIX?

POSIX is like the Geneva Convention for Unix systems. It's a set of standards that everyone agreed to follow (mostly) so that scripts written in 1990 still work in 2025. It's the reason you can write a script on your Mac, deploy it to Ubuntu, and have it run on that ancient Solaris box in the server room that everyone's afraid to touch.

Think of POSIX as the "lowest common denominator" - not in a bad way, but in a "this will definitely work" way. It's the shell scripting equivalent of vanilla ice cream: not exciting, but nobody's allergic to it.

## The Shebang: Your Script's Declaration of Independence

Every script starts with a shebang (no, not that kind). It's the `#!` at the beginning that tells the system what interpreter to use:

```bash
#!/bin/sh
```

This is the POSIX way. Not `#!/bin/bash`, not `#!/usr/bin/env bash`, just plain old `#!/bin/sh`. On most modern systems, `/bin/sh` is actually a symlink to bash or dash, but it runs in POSIX mode, which means no fancy features for you!

### The Shebang Hierarchy of Needs

```bash
#!/bin/sh                    # POSIX - Works everywhere
#!/usr/bin/env sh           # Also POSIX - More portable path
#!/bin/bash                 # Bash - Works on most Linux
#!/usr/bin/env bash         # Bash - More portable
#!/bin/zsh                  # Zsh - You fancy, huh?
#!/usr/bin/env python3      # Wait, that's not shell!
```

Pro tip: `#!/usr/bin/env` is like saying "I don't know where the interpreter is, but the system does." It's the shell equivalent of "I don't know, ask your mother."

## Your First POSIX Script That Doesn't Suck

Let's write something useful - a script that backs up a directory:

```bash
#!/bin/sh
# backup.sh - A POSIX-compliant backup script

# Check if we got an argument
if [ $# -eq 0 ]; then
    echo "Usage: $0 <directory_to_backup>" >&2
    exit 1
fi

# Variables (always uppercase by convention, lowercase by rebellion)
SOURCE_DIR="$1"
BACKUP_DIR="${HOME}/backups"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_NAME="backup_${TIMESTAMP}.tar.gz"

# Check if source directory exists
if [ ! -d "$SOURCE_DIR" ]; then
    echo "Error: Directory '$SOURCE_DIR' does not exist" >&2
    exit 1
fi

# Create backup directory if it doesn't exist
if [ ! -d "$BACKUP_DIR" ]; then
    echo "Creating backup directory: $BACKUP_DIR"
    mkdir -p "$BACKUP_DIR" || exit 1
fi

# Create the backup
echo "Backing up '$SOURCE_DIR' to '$BACKUP_DIR/$BACKUP_NAME'"
tar -czf "$BACKUP_DIR/$BACKUP_NAME" "$SOURCE_DIR" 2>/dev/null

# Check if backup was successful
if [ $? -eq 0 ]; then
    echo "Backup successful!"
    echo "Location: $BACKUP_DIR/$BACKUP_NAME"

    # Show backup size (POSIX way)
    SIZE=$(ls -lh "$BACKUP_DIR/$BACKUP_NAME" | awk '{print $5}')
    echo "Size: $SIZE"
else
    echo "Backup failed!" >&2
    exit 1
fi
```

This script is POSIX-compliant, which means it will work on that BSD server your company refuses to upgrade, your friend's Mac, and your Raspberry Pi running Alpine Linux.

## Variables: Everything is a String (Deal With It)

In POSIX shell, everything is a string. Numbers? Strings. Booleans? What are those? Arrays? One array, and it's not really an array.

### Variable Assignment (No Spaces, Ever!)

```bash
# RIGHT
NAME="John"
AGE=25
IS_COOL="absolutely"

# WRONG - These will make the shell angry
NAME = "John"      # Shell thinks 'NAME' is a command
AGE= 25           # Shell thinks '25' is a command
IS_COOL ="maybe"  # Shell has an existential crisis
```

### Variable Expansion (The Art of the Dollar Sign)

```bash
NAME="World"

echo "Hello, $NAME"           # Basic expansion
echo "Hello, ${NAME}"         # Same, but safer
echo "Hello, ${NAME}!"        # See? Safer!
echo "Hello, ${NAME:-User}"   # Default value if NAME is unset
echo "Hello, ${NAME:=User}"   # Set and use default if unset
echo "${#NAME}"              # Length of the string (5)
```

### The Special Variables (The Usual Suspects)

```bash
echo "$0"    # Script name
echo "$1"    # First argument
echo "$#"    # Number of arguments
echo "$@"    # All arguments (as separate words)
echo "$*"    # All arguments (as a single word)
echo "$?"    # Exit code of last command
echo "$$"    # Process ID of current shell
echo "$!"    # Process ID of last background command
```

## Command Substitution (Two Ways to Skin a Cat)

POSIX gives you two ways to capture command output:

```bash
# Backticks (old school, avoid if possible)
CURRENT_DATE=`date`

# Dollar-parentheses (modern, nestable, preferred)
CURRENT_DATE=$(date)

# Why dollar-parentheses are better:
NESTED=$(echo "Today is $(date +%A)")  # Try nesting backticks. I dare you.
```

## Conditionals: The Test Command's Many Faces

The `test` command (also known as `[`) is your gateway to decision-making:

```bash
# These are all the same
if test -f "file.txt"; then
    echo "File exists"
fi

if [ -f "file.txt" ]; then
    echo "File exists"
fi

# But this is different (and not POSIX!)
if [[ -f "file.txt" ]]; then  # Double brackets are bash/zsh only!
    echo "File exists"
fi
```

### The Test Command's Greatest Hits

```bash
# File tests
[ -f file ]    # Regular file exists
[ -d dir ]     # Directory exists
[ -e path ]    # Path exists (file or directory)
[ -r file ]    # File is readable
[ -w file ]    # File is writable
[ -x file ]    # File is executable
[ -s file ]    # File exists and not empty

# String tests
[ -z "$str" ]       # String is empty
[ -n "$str" ]       # String is not empty
[ "$a" = "$b" ]     # Strings are equal (yes, single =)
[ "$a" != "$b" ]    # Strings are not equal

# Number tests (yes, these are different from strings!)
[ "$a" -eq "$b" ]   # Numbers are equal
[ "$a" -ne "$b" ]   # Numbers are not equal
[ "$a" -gt "$b" ]   # a is greater than b
[ "$a" -lt "$b" ]   # a is less than b
[ "$a" -ge "$b" ]   # a is greater or equal to b
[ "$a" -le "$b" ]   # a is less or equal to b

# Combining conditions (POSIX way)
[ "$a" = "yes" ] && [ "$b" = "no" ]    # AND
[ "$a" = "yes" ] || [ "$b" = "yes" ]   # OR
```

## Loops: Round and Round We Go

### For Loops (The POSIX Way)

```bash
# Loop over arguments
for arg in "$@"; do
    echo "Processing: $arg"
done

# Loop over a list
for fruit in apple banana cherry; do
    echo "I like $fruit"
done

# Loop over files (with globbing)
for file in *.txt; do
    [ -f "$file" ] || continue  # Skip if no .txt files
    echo "Found text file: $file"
done

# Loop over command output
for user in $(cat /etc/passwd | cut -d: -f1); do
    echo "User: $user"
done
```

### While Loops (When You Don't Know When to Stop)

```bash
# Read a file line by line (the right way)
while IFS= read -r line; do
    echo "Line: $line"
done < file.txt

# Classic counter
counter=0
while [ $counter -lt 10 ]; do
    echo "Count: $counter"
    counter=$((counter + 1))  # POSIX arithmetic
done

# Infinite loop (with a way out)
while true; do
    echo "Press Ctrl+C to stop"
    sleep 1
done
```

## Arithmetic (POSIX Can Count!)

POSIX shell can do math, just... awkwardly:

```bash
# Arithmetic expansion
a=5
b=3
sum=$((a + b))         # Addition
diff=$((a - b))        # Subtraction
prod=$((a * b))        # Multiplication
quot=$((a / b))        # Integer division (result: 1)
rem=$((a % b))         # Remainder (result: 2)

# Increment/decrement
counter=0
counter=$((counter + 1))  # Increment
counter=$((counter - 1))  # Decrement

# You can't do floating point in POSIX shell!
# This won't work:
# result=$((3.14 * 2))  # Error!

# For floating point, use bc or awk:
result=$(echo "3.14 * 2" | bc)
result=$(awk 'BEGIN {print 3.14 * 2}')
```

## Input/Output Redirection (The Plumbing)

Redirection is what makes Unix philosophy work - small tools connected together:

```bash
# Basic redirection
echo "Hello" > file.txt        # Overwrite file
echo "World" >> file.txt        # Append to file
cat < file.txt                  # Read from file
cat file.txt 2> errors.txt      # Redirect errors
cat file.txt > out.txt 2>&1     # Redirect both stdout and stderr

# The order matters!
command 2>&1 > file.txt   # WRONG - errors go to original stdout
command > file.txt 2>&1   # RIGHT - both go to file

# Here documents (multiline input)
cat << EOF
This is line 1
This is line 2
Variables work: $USER
EOF

# Here documents with tabs stripped (use tab, not spaces!)
cat <<- EOF
	This line starts with a tab
	So does this one
	The tabs will be stripped
EOF
```

## Pipes and Process Substitution (POSIX Style)

```bash
# Basic pipe
ls -l | grep ".txt" | wc -l    # Count .txt files

# Multiple pipes (the Unix way)
cat /etc/passwd |
    cut -d: -f1 |
    sort |
    uniq |
    wc -l    # Count unique users

# Pipe to while loop
ls *.txt | while read -r file; do
    echo "Processing $file"
done

# Tee - see and save output
ls -l | tee output.txt | grep ".sh"
```

## Functions (Yes, POSIX Has Them!)

POSIX functions are simple but powerful:

```bash
# Function definition (no 'function' keyword in POSIX!)
greet() {
    echo "Hello, ${1:-World}!"
}

# Function with return value (sort of)
is_root() {
    [ "$(id -u)" -eq 0 ]  # Returns exit status of test
}

# Using functions
greet "Alice"              # Output: Hello, Alice!
greet                     # Output: Hello, World!

if is_root; then
    echo "You are root!"
else
    echo "You are not root"
fi

# Function with local variables (wait, POSIX doesn't have local!)
# This is a problem...
calculate() {
    result=$((${1:-0} + ${2:-0}))  # This pollutes global namespace!
    echo $result
}

# Workaround: subshell
calculate_safe() {
    (
        result=$((${1:-0} + ${2:-0}))
        echo $result
    )
}
```

## Error Handling (Because Things Go Wrong)

```bash
# Exit on error (sort of like try-catch, but not)
set -e  # Exit if any command fails

# But be careful!
set -e
false || echo "This still works"  # Doesn't exit
[ -f "nonexistent" ] && echo "Found"  # Doesn't exit

# Better error handling
die() {
    echo "Error: $1" >&2
    exit ${2:-1}
}

# Usage
[ -f "$config_file" ] || die "Config file not found" 2

# Trap signals (cleanup on exit)
cleanup() {
    echo "Cleaning up..."
    rm -f /tmp/tempfile.$$
}
trap cleanup EXIT INT TERM
```

## A Real-World POSIX Script

Let's put it all together with a script that monitors disk usage:

```bash
#!/bin/sh
# disk_monitor.sh - Monitor disk usage and alert

# Configuration
THRESHOLD=80  # Alert when usage exceeds this percentage
CHECK_INTERVAL=60  # Check every N seconds
LOG_FILE="/tmp/disk_monitor.log"

# Functions
log_message() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" >> "$LOG_FILE"
}

check_disk_usage() {
    df -h | grep -v '^Filesystem' | while read -r line; do
        # Parse df output (POSIX compatible)
        usage=$(echo "$line" | awk '{print $5}' | sed 's/%//')
        mount=$(echo "$line" | awk '{print $6}')

        if [ "$usage" -gt "$THRESHOLD" ]; then
            message="WARNING: $mount is at ${usage}% capacity"
            echo "$message"
            log_message "$message"
        fi
    done
}

# Main loop
echo "Starting disk monitor (threshold: ${THRESHOLD}%)"
echo "Press Ctrl+C to stop"
log_message "Monitor started"

while true; do
    check_disk_usage
    sleep "$CHECK_INTERVAL"
done
```

## The POSIX Gotchas (Learn From Others' Pain)

### 1. Word Splitting Will Ruin Your Day
```bash
# WRONG
files="file1.txt file2.txt"
for f in $files; do  # This breaks with spaces in filenames
    rm $f  # This definitely breaks with spaces
done

# RIGHT
for f in file1.txt file2.txt; do
    rm "$f"  # Always quote!
done
```

### 2. Test Command Spacing
```bash
# WRONG
if [$var = "yes"]; then  # Missing spaces!
    echo "Yes"
fi

# RIGHT
if [ "$var" = "yes" ]; then  # Spaces around brackets!
    echo "Yes"
fi
```

### 3. Empty Variables in Tests
```bash
# WRONG
if [ $var = "yes" ]; then  # Breaks if var is empty
    echo "Yes"
fi

# RIGHT
if [ "$var" = "yes" ]; then  # Quote your variables!
    echo "Yes"
fi

# ALSO RIGHT (x-trick for the paranoid)
if [ "x$var" = "xyes" ]; then
    echo "Yes"
fi
```

## POSIX Compliance Checker

Want to make sure your script is POSIX? Here's a meta-script that checks:

```bash
#!/bin/sh
# posix_check.sh - Check if a script is likely POSIX compliant

if [ $# -eq 0 ]; then
    echo "Usage: $0 <script.sh>" >&2
    exit 1
fi

script="$1"
errors=0

# Check for non-POSIX constructs
check_constructs() {
    # Check for bash-isms
    grep -n '\[\[' "$script" && echo "Line $?: [[ ]] is not POSIX" && errors=$((errors + 1))
    grep -n 'function ' "$script" && echo "Line $?: 'function' keyword is not POSIX" && errors=$((errors + 1))
    grep -n '<<<' "$script" && echo "Line $?: Here strings are not POSIX" && errors=$((errors + 1))
    grep -n '\$(' "$script" | grep -v '$((' || true  # Command substitution is OK, arithmetic expansion is OK
}

echo "Checking $script for POSIX compliance..."
check_constructs

if [ $errors -eq 0 ]; then
    echo "No obvious POSIX violations found!"
else
    echo "Found $errors potential issues"
fi
```

## When to Use POSIX

Use POSIX when:
- Your script needs to run everywhere (containers, embedded systems, BSD)
- You're writing system init scripts
- You're writing installation scripts
- You're not sure what shell will be available
- You value portability over features

Don't use POSIX when:
- You need arrays (real ones)
- You need floating-point math
- You need advanced string manipulation
- You're only targeting modern Linux/macOS
- Your sanity is at stake

## The POSIX Philosophy

POSIX is like driving a manual transmission car. Sure, automatic is easier, has more features, and is what most people use. But knowing manual means you can drive anything, anywhere, and you understand what's really happening under the hood.

Plus, you can feel superior to all those bash users with their fancy arrays and process substitution. "Oh, you need `[[` for pattern matching? How quaint. I just use `case`."

## Your POSIX Toolkit

Here's your essential POSIX command reference:

```bash
# Text processing
cat, grep, sed, awk, cut, paste, sort, uniq, tr

# File operations
ls, cp, mv, rm, mkdir, rmdir, touch, chmod, chown

# Process management
ps, kill, wait, sleep, nice, nohup

# System info
date, who, whoami, hostname, uname, df, du

# Utilities
echo, printf, test, expr, true, false, :
```

Master these, and you can write POSIX scripts that will outlive us all.

---

*Next Chapter: Variables and Data Types - Not Your Grandpa's Strings (But Actually, They Kind Of Are)*