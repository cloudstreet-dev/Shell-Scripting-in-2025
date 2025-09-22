# Chapter 6: Bash - The Default Champion

> "Bash is like the Toyota Camry of shells - it's not exciting, but it's everywhere, it's reliable, and it gets the job done." - Every Sysadmin Ever

Welcome to Bash, the Bourne Again Shell, where "again" implies we're doing this whole shell thing over, but better. It's been the default on Linux since forever, was the default on macOS until they got fancy with Zsh, and is probably running half the internet right now. Let's explore why Bash became the champion and what superpowers it has over plain POSIX.

## Why Bash Won the Shell Wars

Bash showed up in 1989 and said, "What if we took the Bourne shell and added... everything?" It's backward compatible with sh (mostly), but adds so many features that going back to POSIX feels like programming with your hands tied behind your back.

### The Bash Advantage

```bash
#!/bin/bash
# bash_advantages.sh - Things you can't do in POSIX sh

# Arrays that actually work
fruits=(apple banana cherry)
echo "${fruits[1]}"  # banana (indexed arrays!)

# Associative arrays (hash maps)
declare -A user_data
user_data[name]="Alice"
user_data[age]=30
echo "${user_data[name]} is ${user_data[age]}"

# Better string manipulation
filename="document.pdf"
echo "${filename%.pdf}"     # document (remove extension)
echo "${filename/pdf/txt}"  # document.txt (substitution)
echo "${filename^^}"        # DOCUMENT.PDF (uppercase)

# Process substitution
diff <(sort file1.txt) <(sort file2.txt)

# Extended globbing
shopt -s extglob
ls !(*.txt)  # List everything except .txt files

# Here strings
grep "pattern" <<< "$variable"

# C-style for loops
for ((i=0; i<10; i++)); do
    echo $i
done

# [[ ]] for better conditionals
if [[ "$string" =~ ^[0-9]+$ ]]; then
    echo "It's a number!"
fi
```

## Bash Arrays: Finally, Real Data Structures

### Indexed Arrays: Lists That Make Sense

```bash
#!/bin/bash
# indexed_arrays.sh - Arrays with actual indices

# Declaration methods
declare -a array1
array2=()
array3=(element1 element2 element3)
array4=([0]="first" [5]="sixth" [2]="third")  # Sparse array!

# Dynamic array building
files=()
while IFS= read -r line; do
    files+=("$line")
done < file_list.txt

# Array operations
colors=(red green blue yellow purple)

# Access
echo "${colors[0]}"          # red (first element)
echo "${colors[-1]}"         # purple (last element)
echo "${colors[@]}"          # All elements
echo "${#colors[@]}"         # 5 (array length)
echo "${!colors[@]}"         # 0 1 2 3 4 (indices)

# Slicing
echo "${colors[@]:1:3}"      # green blue yellow (slice from 1, length 3)
echo "${colors[@]:2}"        # blue yellow purple (from index 2 to end)

# Modification
colors[1]="GREEN"            # Change element
colors+=(orange)             # Append
unset colors[2]              # Remove element (creates sparse array)

# Array as function argument
process_array() {
    local -n arr=$1  # Name reference (Bash 4.3+)
    for element in "${arr[@]}"; do
        echo "Processing: $element"
    done
}

process_array colors

# Copying arrays
copy=("${colors[@]}")        # Deep copy
reference=colors             # Just copies the name

# Searching arrays
contains() {
    local array=$1[@]
    local seeking=$2
    local element

    for element in "${!array}"; do
        if [[ "$element" == "$seeking" ]]; then
            return 0
        fi
    done
    return 1
}

if contains colors "blue"; then
    echo "Found blue!"
fi

# Transforming arrays
uppercase_array=()
for color in "${colors[@]}"; do
    uppercase_array+=("${color^^}")
done

# Joining array elements
IFS=',' joined="${colors[*]}"
echo "$joined"  # red,GREEN,blue,yellow,purple
```

### Associative Arrays: Hash Maps Finally!

```bash
#!/bin/bash
# associative_arrays.sh - Key-value pairs in shell

# Declaration (must use declare -A)
declare -A config
declare -A -g global_config  # Global associative array

# Initialization
declare -A person=(
    [name]="Bob"
    [age]=25
    [city]="New York"
    [occupation]="Developer"
)

# Adding/modifying elements
person[email]="bob@example.com"
person[age]=26

# Accessing
echo "${person[name]}"       # Bob
echo "${person[@]}"          # All values
echo "${!person[@]}"         # All keys
echo "${#person[@]}"         # Number of elements

# Check if key exists
if [[ -v person[phone] ]]; then
    echo "Phone: ${person[phone]}"
else
    echo "No phone number"
fi

# Iterating
for key in "${!person[@]}"; do
    echo "$key: ${person[$key]}"
done

# Complex data structures
declare -A database
database[users]="alice,bob,charlie"
database[hosts]="server1,server2"
database[ports]="3306,5432,27017"

# JSON-like structure (sort of)
declare -A api_response=(
    [status]=200
    [message]="Success"
    [data]='{"id": 123, "name": "test"}'
)

# Configuration management
load_config() {
    local config_file=$1
    while IFS='=' read -r key value; do
        # Skip comments and empty lines
        [[ "$key" =~ ^#.*$ ]] && continue
        [ -z "$key" ] && continue

        # Store in associative array
        config[$key]="$value"
    done < "$config_file"
}

save_config() {
    local config_file=$1
    for key in "${!config[@]}"; do
        echo "${key}=${config[$key]}"
    done > "$config_file"
}

# Nested data (using JSON strings)
declare -A users
users[alice]='{"age": 30, "role": "admin"}'
users[bob]='{"age": 25, "role": "user"}'

# Parse with jq if available
if command -v jq &>/dev/null; then
    alice_age=$(echo "${users[alice]}" | jq -r '.age')
    echo "Alice is $alice_age years old"
fi
```

## String Manipulation: Beyond Basic

```bash
#!/bin/bash
# string_manipulation.sh - Bash string superpowers

text="Hello World from Bash"

# Length
echo "${#text}"              # 21

# Substring extraction
echo "${text:0:5}"          # Hello (from position 0, length 5)
echo "${text:6}"            # World from Bash (from position 6 to end)
echo "${text: -4}"          # Bash (last 4 characters, note the space!)
echo "${text:(-4)}"         # Bash (alternative syntax)

# Case conversion (Bash 4+)
echo "${text,,}"            # hello world from bash (lowercase)
echo "${text^^}"            # HELLO WORLD FROM BASH (uppercase)
echo "${text~~}"            # hELLO wORLD FROM bASH (toggle case)
echo "${text^}"             # Hello World from Bash (capitalize first)
echo "${text^^[aeiou]}"     # HEllO WOrld frOm BAsh (uppercase vowels)

# Pattern deletion
filename="/path/to/file.tar.gz"
echo "${filename#*/}"       # path/to/file.tar.gz (delete shortest from start)
echo "${filename##*/}"      # file.tar.gz (delete longest from start)
echo "${filename%/*}"       # /path/to (delete shortest from end)
echo "${filename%%/*}"      # (empty - deletes everything)
echo "${filename%.gz}"      # /path/to/file.tar (remove .gz)
echo "${filename%.*}"       # /path/to/file.tar (remove last extension)
echo "${filename%%.*}"      # /path/to/file (remove all extensions)

# Pattern substitution
echo "${text/World/Universe}"      # Hello Universe from Bash (first)
echo "${text//o/O}"                # HellO WOrld frOm Bash (all)
echo "${text/#Hello/Hi}"           # Hi World from Bash (anchor start)
echo "${text/%Bash/Shell}"         # Hello World from Shell (anchor end)

# Advanced substitution with patterns
path="/usr/local/bin:/usr/bin:/bin"
echo "${path//:/ }"                # /usr/local/bin /usr/bin /bin
echo "${path//\//_}"               # _usr_local_bin:_usr_bin:_bin

# Conditional substitution
unset var
echo "${var:-default}"             # default (if unset or null)
echo "${var:=default}"             # default (and sets var)
echo "${var:+set}"                 # (empty - var is unset)
echo "${var:?Error: var not set}"  # Error and exit

# String trimming
string="   spaces around   "
# Remove leading spaces
echo "${string#"${string%%[![:space:]]*}"}"
# Remove trailing spaces
echo "${string%"${string##*[![:space:]]}"}"

# Or use built-in parameter expansion (Bash 4.4+)
# shopt -s extglob
# echo "${string##+([[:space:]])}"  # Remove leading spaces
# echo "${string%%+([[:space:]])}"  # Remove trailing spaces
```

## Pattern Matching and Globbing

### Extended Globbing: Patterns on Steroids

```bash
#!/bin/bash
# extended_globbing.sh - Advanced pattern matching

# Enable extended globbing
shopt -s extglob

# Extended glob patterns:
# ?(pattern) - Zero or one occurrence
# *(pattern) - Zero or more occurrences
# +(pattern) - One or more occurrences
# @(pattern) - Exactly one occurrence
# !(pattern) - Everything except pattern

# Examples
ls !(*.txt)                 # Everything except .txt files
ls *.@(jpg|png|gif)        # Image files
ls file+([0-9]).txt        # file1.txt, file12.txt, but not file.txt
ls doc?([0-9]).pdf         # doc.pdf, doc1.pdf, but not doc12.pdf

# Case-insensitive matching
shopt -s nocaseglob
ls *.PDF                    # Matches .pdf, .PDF, .Pdf, etc.

# Null glob (don't fail on no matches)
shopt -s nullglob
files=(*.nonexistent)       # Array will be empty, not contain literal

# Dotglob (include hidden files)
shopt -s dotglob
echo *                      # Includes .hidden files

# Glob star (recursive matching)
shopt -s globstar
echo **/*.txt              # All .txt files recursively
echo **/node_modules/      # All node_modules directories

# Pattern matching in conditionals
if [[ "$filename" == *.@(jpg|jpeg|png) ]]; then
    echo "It's an image"
fi

# Pattern matching with case
case "$filename" in
    *.tar.gz|*.tgz)
        tar xzf "$filename"
        ;;
    *.zip)
        unzip "$filename"
        ;;
    *.@(jpg|png|gif))
        display "$filename"
        ;;
esac

# Advanced file selection
backup_sources() {
    local sources=(
        *.sh                    # Shell scripts
        !(*.bak|*.tmp|*~)     # Exclude backups and temps
        .!(.|)                 # Hidden files except . and ..
    )

    tar czf backup.tar.gz "${sources[@]}"
}
```

### Regular Expressions: Real Pattern Matching

```bash
#!/bin/bash
# regex_matching.sh - POSIX ERE in Bash

# Basic regex matching
if [[ "$email" =~ ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$ ]]; then
    echo "Valid email"
fi

# Capture groups with BASH_REMATCH
string="User: alice, Age: 30"
if [[ "$string" =~ User:\ ([^,]+),\ Age:\ ([0-9]+) ]]; then
    echo "Name: ${BASH_REMATCH[1]}"  # alice
    echo "Age: ${BASH_REMATCH[2]}"   # 30
    echo "Full match: ${BASH_REMATCH[0]}"
fi

# Phone number validation
validate_phone() {
    local phone=$1
    local patterns=(
        '^[0-9]{10}$'                          # 1234567890
        '^[0-9]{3}-[0-9]{3}-[0-9]{4}$'        # 123-456-7890
        '^\([0-9]{3}\) [0-9]{3}-[0-9]{4}$'    # (123) 456-7890
        '^\+1[0-9]{10}$'                       # +11234567890
    )

    for pattern in "${patterns[@]}"; do
        if [[ "$phone" =~ $pattern ]]; then
            echo "Valid phone format"
            return 0
        fi
    done

    echo "Invalid phone format"
    return 1
}

# URL parsing
parse_url() {
    local url=$1
    local regex='^(https?)://([^:/]+)(:([0-9]+))?(/.*)?$'

    if [[ "$url" =~ $regex ]]; then
        echo "Protocol: ${BASH_REMATCH[1]}"
        echo "Host: ${BASH_REMATCH[2]}"
        echo "Port: ${BASH_REMATCH[4]:-80}"
        echo "Path: ${BASH_REMATCH[5]:-/}"
    else
        echo "Invalid URL"
        return 1
    fi
}

# Extract version numbers
extract_version() {
    local string=$1
    if [[ "$string" =~ ([0-9]+)\.([0-9]+)(\.([0-9]+))? ]]; then
        local major="${BASH_REMATCH[1]}"
        local minor="${BASH_REMATCH[2]}"
        local patch="${BASH_REMATCH[4]:-0}"
        echo "$major.$minor.$patch"
    fi
}

# Log parsing
parse_log_line() {
    local line=$1
    local pattern='^\[([^]]+)\] ([A-Z]+): (.*)$'

    if [[ "$line" =~ $pattern ]]; then
        local timestamp="${BASH_REMATCH[1]}"
        local level="${BASH_REMATCH[2]}"
        local message="${BASH_REMATCH[3]}"

        case "$level" in
            ERROR|FATAL)
                echo "🔴 $timestamp: $message"
                ;;
            WARN)
                echo "🟡 $timestamp: $message"
                ;;
            INFO)
                echo "🟢 $timestamp: $message"
                ;;
        esac
    fi
}
```

## Process Substitution: Fake Files from Commands

```bash
#!/bin/bash
# process_substitution.sh - Commands as files

# Basic process substitution
diff <(ls dir1) <(ls dir2)  # Compare directory listings

# Multiple inputs
paste <(seq 1 5) <(seq 6 10)  # Combine sequences side by side

# Output process substitution
# Tee to multiple processes
echo "Important message" | tee >(logger) >(mail -s "Alert" admin@example.com)

# Complex data pipeline
while read -r user; do
    echo "Processing $user"
done < <(cut -d: -f1 /etc/passwd | sort)

# Avoid subshell issues
# This doesn't work (subshell)
count=0
cat file.txt | while read line; do
    ((count++))
done
echo $count  # Still 0!

# This works (process substitution)
count=0
while read line; do
    ((count++))
done < <(cat file.txt)
echo $count  # Correct count

# Named pipe alternative (manual process substitution)
mkfifo pipe1 pipe2
sort file1.txt > pipe1 &
sort file2.txt > pipe2 &
comm pipe1 pipe2
rm pipe1 pipe2

# Real-world example: Parallel log processing
process_logs() {
    paste \
        <(grep ERROR app.log | wc -l) \
        <(grep WARN app.log | wc -l) \
        <(grep INFO app.log | wc -l) |
    while read errors warnings info; do
        echo "Errors: $errors, Warnings: $warnings, Info: $info"
    done
}

# Database dump comparison
compare_databases() {
    diff \
        <(mysqldump db1 | grep -v '^--' | sort) \
        <(mysqldump db2 | grep -v '^--' | sort)
}
```

## Here Documents and Here Strings

```bash
#!/bin/bash
# here_docs_strings.sh - Multiline input methods

# Here document basics
cat << EOF
This is a here document.
Variables are expanded: $USER
Commands too: $(date)
EOF

# Quoted delimiter prevents expansion
cat << 'EOF'
This is literal: $USER
This too: $(date)
EOF

# Indented here document (must use tabs!)
if true; then
    cat <<- EOF
		This line is indented with tabs
		They will be stripped
	EOF
fi

# Here document to variable
read -r -d '' message << EOF
Dear $USER,

This is a multiline message.
Today is $(date +%A).

Regards,
The System
EOF
echo "$message"

# Here document as function input
process_config() {
    while IFS='=' read -r key value; do
        echo "Setting $key to $value"
    done
}

process_config << EOF
database=mydb
username=admin
port=5432
EOF

# Here strings (Bash-specific)
# Single line input without echo
grep "pattern" <<< "$variable"
while read -r word; do
    echo "Word: $word"
done <<< "one two three"

# Here string vs echo | pipe
# This creates a subshell:
echo "$data" | while read line; do
    count=$((count + 1))
done

# This doesn't:
while read line; do
    count=$((count + 1))
done <<< "$data"

# Practical examples
# JSON formatting
format_json() {
    python3 -m json.tool <<< "$1"
}

# SQL execution
run_query() {
    mysql database_name <<< "SELECT * FROM users WHERE id = $1;"
}

# Configuration generation
generate_nginx_config() {
    cat << EOF > /etc/nginx/sites-available/$1
server {
    listen 80;
    server_name $1;
    root /var/www/$1;

    location / {
        try_files \$uri \$uri/ =404;
    }
}
EOF
}
```

## Arithmetic Operations: Math That Works

```bash
#!/bin/bash
# arithmetic.sh - Bash arithmetic capabilities

# Arithmetic expansion $((...))
result=$((2 + 2))
result=$((10 * 5 - 3))
result=$((2 ** 8))  # Exponentiation

# Arithmetic evaluation ((..))
((count++))
((total += value))
((flag = !flag))  # Boolean toggle

# C-style operators
a=5
((a++))     # Post-increment
((++a))     # Pre-increment
((a += 3))  # Compound assignment
((a *= 2))  # Multiply and assign

# Comparison in arithmetic context
if ((a > b)); then
    echo "$a is greater than $b"
fi

# Ternary operator
((max = a > b ? a : b))
result=$((x > 0 ? x : -x))  # Absolute value

# Bitwise operations
((flags = flags | 0x04))    # Set bit
((flags = flags & ~0x04))   # Clear bit
((flags = flags ^ 0x04))    # Toggle bit
((shifted = value << 2))    # Bit shift

# Base conversion
echo $((16#FF))     # 255 (hex to decimal)
echo $((8#77))      # 63 (octal to decimal)
echo $((2#1010))    # 10 (binary to decimal)

# Random numbers
echo $((RANDOM % 100))           # 0-99
echo $((RANDOM % 6 + 1))        # 1-6 (dice roll)

# Floating point with bc
calculate() {
    echo "scale=2; $1" | bc
}

result=$(calculate "3.14 * 2.5")
result=$(echo "scale=4; 22/7" | bc)  # Pi approximation

# Complex calculations
calculate_statistics() {
    local -a numbers=("$@")
    local sum=0
    local count=${#numbers[@]}

    for num in "${numbers[@]}"; do
        ((sum += num))
    done

    local mean=$((sum / count))
    echo "Count: $count"
    echo "Sum: $sum"
    echo "Mean: $mean"

    # Variance (integer math)
    local variance=0
    for num in "${numbers[@]}"; do
        ((diff = num - mean))
        ((variance += diff * diff))
    done
    ((variance = variance / count))
    echo "Variance: $variance"
}

calculate_statistics 10 20 30 40 50
```

## Coprocesses: Background Process Communication

```bash
#!/bin/bash
# coprocesses.sh - Two-way process communication

# Basic coprocess
coproc BC { bc -l; }

# Send calculation to bc
echo "3.14159 * 2" >&${BC[1]}
# Read result
read -r result <&${BC[0]}
echo "Result: $result"

# Kill coprocess
kill $BC_PID

# Named coprocess
coproc PYTHON { python3 -i; }

# Send Python code
cat >&${PYTHON[1]} << 'EOF'
import json
import sys
def process(data):
    obj = json.loads(data)
    obj['processed'] = True
    return json.dumps(obj)
EOF

# Use the Python function
echo "print(process('{\"name\": \"test\"}'))" >&${PYTHON[1]}
read -r response <&${PYTHON[0]}
echo "Response: $response"

# Clean up
kill $PYTHON_PID

# Database connection coprocess
start_db_session() {
    coproc MYSQL { mysql -u user -p password database; }

    query_db() {
        echo "$1" >&${MYSQL[1]}
        local response
        while IFS= read -r -t 0.1 response <&${MYSQL[0]}; do
            echo "$response"
        done
    }
}

# Interactive subprocess wrapper
coproc SSH { ssh user@server; }

remote_exec() {
    echo "$1" >&${SSH[1]}
    while IFS= read -r -t 1 line <&${SSH[0]}; do
        echo "$line"
        [[ "$line" == *"$2"* ]] && break
    done
}

remote_exec "ls -la" "total"
remote_exec "pwd" "/home"
```

## Job Control: Managing Background Tasks

```bash
#!/bin/bash
# job_control.sh - Background job management

# Start background job
long_running_task() {
    for i in {1..10}; do
        echo "Task progress: $i/10"
        sleep 1
    done
}

# Run in background
long_running_task &
job_pid=$!
echo "Started job with PID: $job_pid"

# Wait for specific job
wait $job_pid
echo "Job completed with exit code: $?"

# Multiple background jobs
pids=()
for i in {1..5}; do
    (
        sleep $((RANDOM % 5))
        echo "Job $i completed"
    ) &
    pids+=($!)
done

# Wait for all jobs
for pid in "${pids[@]}"; do
    wait $pid
done
echo "All jobs completed"

# Job control commands
jobs                # List jobs
fg %1              # Bring job 1 to foreground
bg %1              # Send job 1 to background
kill %1            # Kill job 1
disown %1          # Detach job from shell

# Parallel execution with limit
run_parallel() {
    local max_jobs=$1
    shift
    local commands=("$@")

    for cmd in "${commands[@]}"; do
        # Wait if too many jobs
        while [ $(jobs -r | wc -l) -ge $max_jobs ]; do
            sleep 0.1
        done

        # Start new job
        eval "$cmd" &
    done

    # Wait for remaining jobs
    wait
}

# Use parallel execution
commands=(
    "sleep 2; echo Task 1"
    "sleep 1; echo Task 2"
    "sleep 3; echo Task 3"
    "sleep 1; echo Task 4"
)
run_parallel 2 "${commands[@]}"

# Trap for cleanup
cleanup() {
    echo "Cleaning up background jobs..."
    jobs -p | xargs -r kill 2>/dev/null
}
trap cleanup EXIT INT TERM
```

## Signal Handling and Traps

```bash
#!/bin/bash
# signal_handling.sh - Robust signal management

# Basic trap
trap 'echo "Ctrl+C pressed"' INT

# Multiple signals
trap 'cleanup' EXIT INT TERM HUP

# Cleanup function
cleanup() {
    echo "Performing cleanup..."
    rm -f /tmp/tempfile.$$
    [ -n "$SERVER_PID" ] && kill $SERVER_PID 2>/dev/null
    exit
}

# Ignore signals
trap '' HUP  # Ignore hangup
trap - INT   # Reset to default

# Debug trap (runs before each command)
trap 'echo "Executing: $BASH_COMMAND"' DEBUG

# Error trap
set -e
trap 'echo "Error on line $LINENO"' ERR

# Return trap (function returns)
trap 'echo "Function returned $?"' RETURN

# Complex signal handling
handle_shutdown() {
    echo "Shutdown signal received"
    # Graceful shutdown
    save_state
    close_connections
    exit 0
}

handle_reload() {
    echo "Reload signal received"
    # Reload configuration
    load_config
}

trap handle_shutdown TERM INT
trap handle_reload HUP

# Signal sender
send_signal() {
    local signal=$1
    local pid=$2
    kill -s "$signal" "$pid"
}

# Wait with timeout
wait_with_timeout() {
    local pid=$1
    local timeout=$2

    (
        sleep "$timeout"
        kill -TERM "$pid" 2>/dev/null
    ) &
    local killer=$!

    wait "$pid"
    local result=$?

    kill "$killer" 2>/dev/null
    wait "$killer" 2>/dev/null

    return $result
}

# Graceful degradation
safe_execute() {
    local timeout=${1:-30}
    shift

    "$@" &
    local pid=$!

    if wait_with_timeout "$pid" "$timeout"; then
        echo "Command completed successfully"
    else
        echo "Command timed out or failed"
        return 1
    fi
}
```

## Bash Options and Settings

```bash
#!/bin/bash
# bash_options.sh - Shell behavior configuration

# Strict mode
set -euo pipefail
# -e: Exit on error
# -u: Error on undefined variables
# -o pipefail: Pipe fails if any command fails

# Debugging
set -x  # Print commands before execution
set -v  # Print lines as they're read

# Set options
set -o noclobber    # Don't overwrite files with >
set -o nounset      # Error on undefined variables
set -o errexit      # Exit on error
set -o errtrace     # Inherit ERROR trap
set -o functrace    # Inherit DEBUG and RETURN traps

# Shopt options (Bash-specific)
shopt -s nullglob   # Empty glob returns nothing
shopt -s dotglob    # Include hidden files in globs
shopt -s extglob    # Extended pattern matching
shopt -s globstar   # ** for recursive matching
shopt -s nocaseglob # Case-insensitive globbing
shopt -s cdspell    # Correct minor cd errors
shopt -s dirspell   # Correct directory spelling
shopt -s autocd     # cd by typing directory name
shopt -s checkjobs  # Check jobs before exit

# History options
shopt -s histappend # Append to history
shopt -s cmdhist    # Multiline commands as one
export HISTCONTROL=ignoredups:erasedups
export HISTSIZE=10000
export HISTFILESIZE=10000
export HISTTIMEFORMAT="%Y-%m-%d %H:%M:%S "

# Prompt command (runs before each prompt)
export PROMPT_COMMAND='history -a; history -n'

# Check current settings
echo "Current set options:"
set -o

echo "Current shopt options:"
shopt

# Save and restore options
save_options() {
    SAVED_OPTIONS=$(set +o)
    SAVED_SHOPT=$(shopt -p)
}

restore_options() {
    eval "$SAVED_OPTIONS"
    eval "$SAVED_SHOPT"
}

# Conditional execution based on options
if shopt -q extglob; then
    echo "Extended globbing is enabled"
fi

if [[ $- == *i* ]]; then
    echo "Interactive shell"
fi

if [[ $- == *x* ]]; then
    echo "Debug mode is on"
fi
```

Bash truly is the default champion - it took everything good about the Bourne shell and added every feature anyone ever asked for. It's not perfect, but it's powerful, ubiquitous, and gets the job done. Master Bash, and you'll be productive on virtually any Unix-like system.

---

*Next Chapter: Advanced Bash - Playing with Fire (Where We Do Things That Make Senior Developers Nervous)*