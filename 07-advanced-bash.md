# Chapter 7: Advanced Bash - Playing with Fire

> "With great Bash comes great responsibility... and the ability to accidentally delete your entire filesystem with a typo." - Every Senior Developer's War Story

Welcome to the deep end of Bash, where we use features that make junior developers nervous and senior developers nostalgic for the days when they too could sleep at night. This is where Bash stops being a simple scripting language and starts being a foot-gun with a hair trigger.

## Advanced I/O Redirection: Beyond Simple Pipes

### File Descriptors: More Than Just 0, 1, and 2

```bash
#!/bin/bash
# file_descriptors.sh - Playing with all the file descriptors

# The standard three
# 0 - stdin
# 1 - stdout
# 2 - stderr

# Creating custom file descriptors (3-9 are safe to use)
exec 3< input.txt           # Open fd 3 for reading
exec 4> output.txt          # Open fd 4 for writing
exec 5<> bidirectional.txt  # Open fd 5 for read/write

# Using custom descriptors
echo "Writing to fd 4" >&4
read -u 3 line              # Read from fd 3
echo "Read from fd 3: $line"

# Saving and restoring descriptors
exec 6>&1  # Save stdout to fd 6
exec 1>log.txt  # Redirect stdout to file
echo "This goes to log.txt"
exec 1>&6  # Restore stdout from fd 6
exec 6>&-  # Close fd 6
echo "This goes to screen"

# Swapping stdout and stderr
command 3>&1 1>&2 2>&3 3>&-

# Advanced logging pattern
log_with_tee() {
    # Save stdout and stderr
    exec 3>&1 4>&2
    # Redirect to log files
    exec 1> >(tee -a stdout.log >&3)
    exec 2> >(tee -a stderr.log >&4)

    # Your commands here
    echo "This goes to stdout and stdout.log"
    echo "This is an error" >&2

    # Restore
    exec 1>&3 2>&4
    exec 3>&- 4>&-
}

# Reading and writing to same file
exec 3<> data.txt
while read -u 3 line; do
    modified=$(echo "$line" | tr 'a-z' 'A-Z')
    echo "$modified" >&3
done
exec 3>&-

# Network I/O with /dev/tcp (if compiled with --enable-net-redirections)
# Check if available
if [[ ! -z "${BASH_VERSION}" ]] && [[ "${BASH_VERSION}" > "2.04" ]]; then
    # HTTP request
    exec 3<>/dev/tcp/example.com/80
    echo -e "GET / HTTP/1.1\r\nHost: example.com\r\n\r\n" >&3
    cat <&3
    exec 3>&-

    # Simple TCP client
    exec 3<>/dev/tcp/localhost/8080
    echo "Hello, server!" >&3
    read -u 3 response
    echo "Server said: $response"
    exec 3>&-
fi
```

### Process Substitution Advanced Patterns

```bash
#!/bin/bash
# process_substitution_advanced.sh

# Multiple process substitutions
comm <(sort file1.txt | uniq) <(sort file2.txt | uniq)

# Process substitution with tee
tee >(grep ERROR > errors.log) \
    >(grep WARN > warnings.log) \
    >(grep INFO > info.log) < app.log

# Bidirectional process substitution
mkfifo pipe1 pipe2
sort file1.txt > pipe1 &
sort file2.txt > pipe2 &
join pipe1 pipe2
rm pipe1 pipe2

# Process substitution in loops
while IFS= read -r line; do
    echo "Processing: $line"
done < <(find . -type f -name "*.sh" -exec basename {} \;)

# Comparing command outputs
if diff <(command1) <(command2) >/dev/null; then
    echo "Outputs are identical"
else
    echo "Outputs differ"
fi

# Real-time log monitoring
monitor_logs() {
    paste <(tail -f app.log | grep ERROR) \
          <(tail -f app.log | grep SUCCESS) |
    while IFS=$'\t' read -r error success; do
        [[ -n "$error" ]] && echo "ERROR: $error"
        [[ -n "$success" ]] && echo "SUCCESS: $success"
    done
}

# Database migration verification
verify_migration() {
    diff <(
        mysql -u root olddb -e "SHOW TABLES" | sort
    ) <(
        mysql -u root newdb -e "SHOW TABLES" | sort
    ) && echo "Table structure matches"
}
```

## Advanced Parameter Expansion

### The Dark Arts of ${}

```bash
#!/bin/bash
# parameter_expansion_wizardry.sh

# Indirect expansion (variable variables)
var_name="greeting"
greeting="Hello, World!"
echo "${!var_name}"  # Hello, World!

# Array expansion tricks
array=(one two three four five)

# Get array slice
echo "${array[@]:1:3}"   # two three four

# Get array length
echo "${#array[@]}"      # 5

# Get string length of each element
for element in "${array[@]}"; do
    echo "${#element}"
done

# Transform array elements
echo "${array[@]^}"      # One Two Three Four Five (capitalize)
echo "${array[@]^^}"     # ONE TWO THREE FOUR FIVE (uppercase)
echo "${array[@],,}"     # one two three four five (lowercase)

# Pattern substitution on arrays
files=(document.txt image.png script.sh data.csv)
echo "${files[@]%.???}"  # Remove 3-char extensions
echo "${files[@]/./_}"   # Replace . with _

# Prefix/suffix all array elements
echo "${array[@]/#/prefix_}"   # Add prefix
echo "${array[@]/%/_suffix}"   # Add suffix

# Advanced string operations
string="Hello:World:From:Bash"

# Split into array using IFS
IFS=':' read -ra parts <<< "$string"
echo "${parts[2]}"  # From

# Get substring by pattern
echo "${string#*:}"    # World:From:Bash (remove up to first :)
echo "${string##*:}"   # Bash (remove up to last :)
echo "${string%:*}"    # Hello:World:From (remove from last :)
echo "${string%%:*}"   # Hello (remove from first :)

# Conditional expansion with patterns
filename="test.sh"
echo "${filename/#test/prod}"  # prod.sh (replace if starts with)
echo "${filename/%sh/bash}"    # test.bash (replace if ends with)

# Escape special characters
dangerous='$USER $(whoami) `pwd`'
echo "${dangerous@Q}"  # Properly quoted for re-input
echo "${dangerous@E}"  # Expand escape sequences
echo "${dangerous@P}"  # Expand like PS1
echo "${dangerous@A}"  # Assignment form
echo "${dangerous@a}"  # Attributes

# Name reference magic
create_dynamic_var() {
    local -n ref=$1
    ref="Dynamic value"
}

my_var=""
create_dynamic_var my_var
echo "$my_var"  # Dynamic value

# Array name references
declare -a array1=(a b c)
declare -n array_ref=array1
echo "${array_ref[1]}"  # b
array_ref[3]=d
echo "${array1[@]}"  # a b c d
```

## Advanced Functions and Namespaces

### Function Libraries with Namespaces

```bash
#!/bin/bash
# namespaces.sh - Organizing code like a pro

# Create namespace using associative array
declare -gA StringUtils
declare -gA FileUtils
declare -gA NetworkUtils

# String utilities namespace
StringUtils[trim]='string::trim'
string::trim() {
    local var="$*"
    var="${var#"${var%%[![:space:]]*}"}"
    var="${var%"${var##*[![:space:]]}"}"
    echo -n "$var"
}

StringUtils[split]='string::split'
string::split() {
    local string=$1
    local delimiter=$2
    local -n result=$3
    IFS="$delimiter" read -ra result <<< "$string"
}

StringUtils[join]='string::join'
string::join() {
    local delimiter=$1
    shift
    local first=1
    for element in "$@"; do
        [[ $first -eq 0 ]] && printf "%s" "$delimiter"
        printf "%s" "$element"
        first=0
    done
    echo
}

# Use namespace functions
${StringUtils[trim]} "  hello  "
${StringUtils[join]} "," apple banana cherry

# File utilities namespace
FileUtils[safe_rm]='file::safe_rm'
file::safe_rm() {
    local trash_dir="${HOME}/.trash/$(date +%Y%m%d)"
    mkdir -p "$trash_dir"
    for file in "$@"; do
        [[ -e "$file" ]] && mv "$file" "$trash_dir/" && echo "Trashed: $file"
    done
}

FileUtils[atomic_write]='file::atomic_write'
file::atomic_write() {
    local file=$1
    local content=$2
    local temp_file="${file}.$$"

    echo "$content" > "$temp_file"
    if [[ -s "$temp_file" ]]; then
        mv -f "$temp_file" "$file"
        return 0
    else
        rm -f "$temp_file"
        return 1
    fi
}

# Object-oriented style
class::Person() {
    local action=$1
    shift

    case "$action" in
        new)
            local name=$1
            local age=$2
            declare -gA "person_${name}"
            local -n person="person_${name}"
            person[name]="$name"
            person[age]="$age"
            ;;
        get)
            local name=$1
            local property=$2
            local -n person="person_${name}"
            echo "${person[$property]}"
            ;;
        set)
            local name=$1
            local property=$2
            local value=$3
            local -n person="person_${name}"
            person[$property]="$value"
            ;;
        delete)
            local name=$1
            unset "person_${name}"
            ;;
    esac
}

# Usage
class::Person new "Alice" 30
class::Person get "Alice" age  # 30
class::Person set "Alice" city "New York"
class::Person get "Alice" city  # New York
```

### Metaprogramming in Bash

```bash
#!/bin/bash
# metaprogramming.sh - Code that writes code

# Dynamic function creation
create_getter_setter() {
    local property=$1

    # Create getter
    eval "get_${property}() { echo \"\${${property}}\"; }"

    # Create setter
    eval "set_${property}() { ${property}=\"\$1\"; }"
}

# Create getters and setters
for prop in name age email; do
    create_getter_setter "$prop"
done

# Use them
set_name "Bob"
set_age 25
echo "Name: $(get_name), Age: $(get_age)"

# Method missing pattern
method_missing() {
    local method=$1
    shift

    if [[ "$method" == get_* ]]; then
        local property="${method#get_}"
        echo "${!property}"
    elif [[ "$method" == set_* ]]; then
        local property="${method#set_}"
        eval "${property}=\"$1\""
    else
        echo "Unknown method: $method" >&2
        return 1
    fi
}

# Catch all undefined functions
command_not_found_handle() {
    method_missing "$@"
}

# Aspect-oriented programming
add_logging() {
    local func=$1
    local original="original_${func}"

    # Rename original function
    eval "$(declare -f "$func" | sed "1s/${func}/${original}/")"

    # Create wrapper
    eval "
    ${func}() {
        echo \"[LOG] Calling ${func} with args: \$*\" >&2
        local result
        ${original} \"\$@\"
        result=\$?
        echo \"[LOG] ${func} returned: \$result\" >&2
        return \$result
    }
    "
}

# Add logging to existing function
my_function() {
    echo "Doing something with $1"
}

add_logging my_function
my_function "test"  # Now with automatic logging!

# Memoization decorator
memoize() {
    local func=$1
    local cache_var="cache_${func}"
    declare -gA "$cache_var"

    local original="original_${func}"
    eval "$(declare -f "$func" | sed "1s/${func}/${original}/")"

    eval "
    ${func}() {
        local key=\"\$*\"
        local -n cache=\"${cache_var}\"

        if [[ -n \"\${cache[\$key]}\" ]]; then
            echo \"\${cache[\$key]}\"
            return 0
        fi

        local result=\$(${original} \"\$@\")
        cache[\$key]=\"\$result\"
        echo \"\$result\"
    }
    "
}

# Expensive function
fibonacci() {
    local n=$1
    [[ $n -le 1 ]] && echo $n && return
    echo $(( $(fibonacci $((n-1))) + $(fibonacci $((n-2))) ))
}

memoize fibonacci
time fibonacci 20  # Fast after memoization!
```

## Coprocesses and Background Jobs

### Advanced Coprocess Patterns

```bash
#!/bin/bash
# coprocess_mastery.sh

# Python interpreter coprocess
start_python() {
    coproc PYTHON {
        python3 -i 2>&1
    }

    # Wait for prompt
    read -t 1 -u ${PYTHON[0]} prompt

    python_exec() {
        local code=$1
        echo "$code" >&${PYTHON[1]}

        local output=""
        local line
        while IFS= read -t 0.1 -u ${PYTHON[0]} line; do
            [[ "$line" == ">>> "* ]] && break
            output+="$line"$'\n'
        done
        echo "$output"
    }

    python_import() {
        python_exec "import $1"
    }

    python_close() {
        echo "exit()" >&${PYTHON[1]}
        wait $PYTHON_PID 2>/dev/null
    }
}

# Usage
start_python
python_import json
python_import requests
result=$(python_exec "print(2 + 2)")
echo "Python says: $result"
python_close

# Database connection pool
declare -a DB_POOL
declare -i DB_POOL_SIZE=5

init_db_pool() {
    for i in $(seq 0 $((DB_POOL_SIZE - 1))); do
        coproc "DB_$i" {
            mysql -u user -ppassword database 2>&1
        }
        eval "DB_POOL[$i]=\$DB_${i}_PID"
    done
}

get_db_connection() {
    for i in "${!DB_POOL[@]}"; do
        if kill -0 "${DB_POOL[$i]}" 2>/dev/null; then
            echo "$i"
            return 0
        fi
    done
    return 1
}

query_db() {
    local conn=$(get_db_connection)
    [[ -z "$conn" ]] && return 1

    local query=$1
    eval "echo \"\$query\" >&\${DB_${conn}[1]}"
    eval "cat <&\${DB_${conn}[0]}"
}

# Parallel command execution with coprocesses
parallel_exec() {
    local -a pids=()
    local -a results=()

    for cmd in "$@"; do
        coproc { eval "$cmd"; } 2>&1
        pids+=($COPROC_PID)
        eval "exec {fd}<&\${COPROC[0]}"
        results+=($fd)
    done

    for i in "${!pids[@]}"; do
        wait "${pids[$i]}"
        cat <&"${results[$i]}"
        eval "exec ${results[$i]}<&-"
    done
}

# Real-time monitoring with coprocess
monitor_system() {
    coproc MONITOR {
        while true; do
            echo "CPU: $(top -bn1 | grep "Cpu(s)" | awk '{print $2}')"
            echo "MEM: $(free -h | awk '/^Mem:/ {print $3 "/" $2}')"
            echo "DISK: $(df -h / | awk 'NR==2 {print $3 "/" $2}')"
            echo "---"
            sleep 1
        done
    }

    # Read monitoring data
    while read -t 2 -u ${MONITOR[0]} line; do
        [[ "$line" == "---" ]] && break
        echo "$(date +%T): $line"
    done

    # Stop monitoring
    kill $MONITOR_PID
}
```

## Signal Handling and IPC

### Advanced Signal Patterns

```bash
#!/bin/bash
# signal_mastery.sh

# Signal queue implementation
declare -a SIGNAL_QUEUE
declare -i SIGNAL_PROCESSING=0

signal_handler() {
    local signal=$1
    SIGNAL_QUEUE+=("$signal:$(date +%s)")

    # If not already processing, start processing
    if [[ $SIGNAL_PROCESSING -eq 0 ]]; then
        SIGNAL_PROCESSING=1
        process_signals &
    fi
}

process_signals() {
    while [[ ${#SIGNAL_QUEUE[@]} -gt 0 ]]; do
        local signal_info="${SIGNAL_QUEUE[0]}"
        SIGNAL_QUEUE=("${SIGNAL_QUEUE[@]:1}")  # Remove first element

        local signal="${signal_info%:*}"
        local timestamp="${signal_info#*:}"

        case "$signal" in
            USR1)
                echo "Processing USR1 received at $timestamp"
                # Handle USR1
                ;;
            USR2)
                echo "Processing USR2 received at $timestamp"
                # Handle USR2
                ;;
        esac

        sleep 0.1  # Simulate processing
    done

    SIGNAL_PROCESSING=0
}

trap 'signal_handler USR1' USR1
trap 'signal_handler USR2' USR2

# Inter-process communication via signals
send_data_via_signals() {
    local target_pid=$1
    local data=$2

    # Convert data to binary and send bit by bit
    for (( i=0; i<${#data}; i++ )); do
        char="${data:i:1}"
        ascii=$(printf "%d" "'$char")

        for (( bit=7; bit>=0; bit-- )); do
            if (( (ascii >> bit) & 1 )); then
                kill -USR1 "$target_pid"
            else
                kill -USR2 "$target_pid"
            fi
            sleep 0.01
        done
    done
}

receive_data_via_signals() {
    local received_bits=""
    local bit_count=0

    trap 'received_bits="${received_bits}1"; ((bit_count++))' USR1
    trap 'received_bits="${received_bits}0"; ((bit_count++))' USR2

    while true; do
        if [[ $bit_count -ge 8 ]]; then
            # Convert 8 bits to character
            local byte="${received_bits:0:8}"
            received_bits="${received_bits:8}"
            bit_count=$((bit_count - 8))

            local decimal=$((2#$byte))
            printf "\\$(printf '%03o' $decimal)"
        fi

        sleep 0.01
    done
}

# Graceful shutdown with signal handling
declare -i SHUTDOWN=0
declare -a CLEANUP_TASKS=()

register_cleanup() {
    CLEANUP_TASKS+=("$1")
}

graceful_shutdown() {
    echo "Initiating graceful shutdown..."
    SHUTDOWN=1

    # Execute cleanup tasks in reverse order
    for (( i=${#CLEANUP_TASKS[@]}-1; i>=0; i-- )); do
        echo "Executing cleanup: ${CLEANUP_TASKS[i]}"
        eval "${CLEANUP_TASKS[i]}"
    done

    # Wait for background jobs
    for job in $(jobs -p); do
        echo "Waiting for job $job..."
        kill -TERM "$job" 2>/dev/null
        wait "$job" 2>/dev/null
    done

    echo "Shutdown complete"
    exit 0
}

trap graceful_shutdown SIGTERM SIGINT

# Register cleanup tasks
register_cleanup "sync"
register_cleanup "echo 'Closing database connections'"
register_cleanup "rm -f /tmp/lockfile.$$"

# Main loop with shutdown check
while [[ $SHUTDOWN -eq 0 ]]; do
    # Do work
    sleep 1
done
```

## Advanced Debugging and Profiling

### Bash Debugging Techniques

```bash
#!/bin/bash
# debugging_toolkit.sh

# Debug levels
declare -i DEBUG_LEVEL=0
DEBUG_NONE=0
DEBUG_ERROR=1
DEBUG_WARN=2
DEBUG_INFO=3
DEBUG_TRACE=4

debug_log() {
    local level=$1
    shift

    [[ $level -gt $DEBUG_LEVEL ]] && return

    local color=""
    local prefix=""

    case $level in
        $DEBUG_ERROR)
            color="\033[31m"  # Red
            prefix="ERROR"
            ;;
        $DEBUG_WARN)
            color="\033[33m"  # Yellow
            prefix="WARN"
            ;;
        $DEBUG_INFO)
            color="\033[32m"  # Green
            prefix="INFO"
            ;;
        $DEBUG_TRACE)
            color="\033[34m"  # Blue
            prefix="TRACE"
            ;;
    esac

    echo -e "${color}[${prefix}] ${BASH_SOURCE[1]}:${BASH_LINENO[0]} ${FUNCNAME[1]}(): $*\033[0m" >&2
}

# Execution tracer
trace_execution() {
    set -o functrace
    trap 'debug_log $DEBUG_TRACE "Executing: $BASH_COMMAND"' DEBUG
}

# Call stack printer
print_call_stack() {
    local frame=0
    echo "Call stack:" >&2
    while caller $frame; do
        ((frame++))
    done | while read line func file; do
        echo "  at $func ($file:$line)" >&2
    done
}

# Error handler with stack trace
error_handler() {
    local line=$1
    local exit_code=$2

    debug_log $DEBUG_ERROR "Command failed with exit code $exit_code at line $line"
    print_call_stack

    # Dump variables
    debug_log $DEBUG_ERROR "Variable dump:"
    for var in $(compgen -v); do
        [[ "$var" =~ ^(BASH|FUNCNAME|_) ]] && continue
        debug_log $DEBUG_ERROR "  $var=${!var}"
    done
}

trap 'error_handler $LINENO $?' ERR

# Profiling functions
declare -A PROFILE_DATA

profile_start() {
    local name=$1
    PROFILE_DATA["${name}_start"]=$(date +%s%N)
}

profile_end() {
    local name=$1
    local start="${PROFILE_DATA["${name}_start"]}"
    local end=$(date +%s%N)
    local duration=$(( (end - start) / 1000000 ))  # Convert to milliseconds

    PROFILE_DATA["${name}_duration"]=$duration
    PROFILE_DATA["${name}_count"]=$(( ${PROFILE_DATA["${name}_count"]:-0} + 1 ))
    PROFILE_DATA["${name}_total"]=$(( ${PROFILE_DATA["${name}_total"]:-0} + duration ))

    debug_log $DEBUG_INFO "Profile: $name took ${duration}ms"
}

profile_report() {
    echo "Performance Profile Report:"
    echo "=========================="

    for key in "${!PROFILE_DATA[@]}"; do
        [[ "$key" == *_count ]] || continue
        local name="${key%_count}"
        local count="${PROFILE_DATA["${name}_count"]}"
        local total="${PROFILE_DATA["${name}_total"]}"
        local average=$(( total / count ))

        printf "%-20s: %5d calls, %8dms total, %6dms average\n" \
            "$name" "$count" "$total" "$average"
    done
}

# Memory profiling
memory_snapshot() {
    local label=$1
    local mem_usage=$(ps -o rss= -p $$)
    debug_log $DEBUG_INFO "Memory [$label]: ${mem_usage}KB"
}

# Function wrapper for automatic profiling
wrap_function() {
    local func=$1
    local original="original_${func}"

    # Rename original
    eval "$(declare -f "$func" | sed "1s/${func}/${original}/")"

    # Create wrapper
    eval "
    ${func}() {
        profile_start '${func}'
        memory_snapshot '${func}_start'

        ${original} \"\$@\"
        local result=\$?

        memory_snapshot '${func}_end'
        profile_end '${func}'

        return \$result
    }
    "
}

# Example usage
slow_function() {
    sleep 0.1
    for i in {1..1000}; do
        echo "$i" > /dev/null
    done
}

wrap_function slow_function
DEBUG_LEVEL=$DEBUG_INFO

slow_function
slow_function
slow_function

profile_report
```

## Network Programming in Bash

### TCP/UDP Networking

```bash
#!/bin/bash
# network_programming.sh

# Simple HTTP server
http_server() {
    local port=${1:-8080}

    while true; do
        # Wait for connection
        {
            read -r request
            read -r path protocol

            # Read headers
            while read -r header; do
                [[ "$header" == $'\r' ]] && break
            done

            # Generate response
            cat << EOF
HTTP/1.1 200 OK
Content-Type: text/html
Connection: close

<html>
<head><title>Bash HTTP Server</title></head>
<body>
<h1>Hello from Bash!</h1>
<p>You requested: $path</p>
<p>Time: $(date)</p>
</body>
</html>
EOF
        } | nc -l -p "$port" -q 1
    done
}

# WebSocket client (basic)
websocket_connect() {
    local host=$1
    local port=$2
    local path=${3:-/}

    # Generate WebSocket key
    local key=$(openssl rand -base64 16)

    exec 3<>/dev/tcp/"$host"/"$port"

    # Send handshake
    cat >&3 << EOF
GET $path HTTP/1.1
Host: $host:$port
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: $key
Sec-WebSocket-Version: 13

EOF

    # Read response
    while IFS= read -r -t 1 line <&3; do
        echo "Response: $line"
        [[ "$line" == $'\r' ]] && break
    done

    # Now you can send/receive WebSocket frames
    # (Frame encoding/decoding would go here)
}

# Port scanner
scan_ports() {
    local host=$1
    local start_port=${2:-1}
    local end_port=${3:-1024}

    echo "Scanning $host ports $start_port-$end_port"

    for port in $(seq "$start_port" "$end_port"); do
        timeout 0.1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null &&
            echo "Port $port: OPEN"
    done
}

# DNS lookup via UDP
dns_lookup() {
    local domain=$1
    local dns_server=${2:-8.8.8.8}

    # This is simplified - real DNS requires packet crafting
    exec 3<>/dev/udp/"$dns_server"/53

    # Send query (would need proper DNS packet format)
    echo -n "$domain" >&3

    # Read response
    timeout 1 cat <&3

    exec 3>&-
}

# TCP proxy/forwarder
tcp_proxy() {
    local listen_port=$1
    local target_host=$2
    local target_port=$3

    while true; do
        # Create named pipes for bidirectional communication
        mkfifo pipe_in pipe_out 2>/dev/null

        # Start proxy
        nc -l -p "$listen_port" < pipe_out |
            nc "$target_host" "$target_port" |
            tee pipe_in > pipe_out &

        # Wait for connection to close
        wait

        # Cleanup
        rm -f pipe_in pipe_out
    done
}

# Simple load balancer
load_balancer() {
    local listen_port=$1
    shift
    local -a backends=("$@")
    local current=0

    while true; do
        # Round-robin selection
        local backend="${backends[$current]}"
        local host="${backend%:*}"
        local port="${backend#*:}"

        # Forward connection
        nc -l -p "$listen_port" -c "nc $host $port" &

        # Move to next backend
        current=$(( (current + 1) % ${#backends[@]} ))

        sleep 0.1
    done
}
```

## Bash Internals and Optimization

### Understanding Bash Execution

```bash
#!/bin/bash
# bash_internals.sh

# Command lookup order demonstration
demonstrate_lookup() {
    # 1. Aliases (interactive shells)
    alias ll='ls -l'

    # 2. Functions
    ls() {
        echo "Function ls called"
        command ls "$@"
    }

    # 3. Builtins
    type cd  # cd is a shell builtin

    # 4. Hash table
    hash -l  # Show command hash table

    # 5. PATH search
    which ls  # Show path to external command

    # Force specific type
    \ls          # Bypass alias
    command ls   # Bypass function and alias
    builtin cd   # Force builtin
    env ls       # Force external command
}

# Subshell optimization
expensive_operation() {
    sleep 1
    echo "Result"
}

# Bad: Creates subshell
result=$(expensive_operation)

# Good: Process substitution
read -r result < <(expensive_operation)

# Bad: Pipe creates subshell
echo "data" | while read line; do
    counter=$((counter + 1))  # Lost after loop
done

# Good: Here-string
while read line; do
    counter=$((counter + 1))  # Preserved
done <<< "data"

# Fork optimization
# Bad: Many forks
for file in *.txt; do
    cat "$file" | grep "pattern" | wc -l
done

# Good: Fewer forks
grep -c "pattern" *.txt

# Bad: Command substitution in loop
for i in {1..1000}; do
    result=$(echo "$i * 2" | bc)
done

# Good: Arithmetic expansion
for i in {1..1000}; do
    result=$((i * 2))
done

# Compilation and caching
compile_script() {
    local script=$1

    # Pre-compile regex
    local -r PATTERN='^[0-9]+$'

    # Cache compiled functions
    if [[ ! -f "${script}.compiled" ]]; then
        # Extract and compile functions
        declare -f > "${script}.compiled"
    fi

    # Source compiled functions
    source "${script}.compiled"
}

# String building optimization
# Bad: String concatenation in loop
result=""
for i in {1..1000}; do
    result="${result}Line $i\n"
done

# Good: Array then join
declare -a lines=()
for i in {1..1000}; do
    lines+=("Line $i")
done
printf "%s\n" "${lines[@]}"

# Memory management
monitor_memory() {
    local cmd=$1

    # Before
    local before=$(ps -o rss= -p $$)

    # Execute
    eval "$cmd"

    # After
    local after=$(ps -o rss= -p $$)

    echo "Memory delta: $(( after - before ))KB"
}

# Cleanup large variables
cleanup_memory() {
    # Unset large arrays
    unset large_array

    # Clear associative arrays
    for key in "${!hash[@]}"; do
        unset "hash[$key]"
    done

    # Trigger garbage collection (sort of)
    exec bash --norc --noprofile
}
```

Advanced Bash is powerful, dangerous, and occasionally incomprehensible. It's the difference between using a tool and understanding how the tool works. Master these techniques, and you'll write scripts that are fast, robust, and maintainable. Abuse them, and you'll write scripts that nobody, including future you, will understand.

---

*Next Chapter: Real-World Bash Scripts (Where Theory Meets Practice and Usually Loses)*