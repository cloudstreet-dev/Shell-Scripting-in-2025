# Chapter 4: Control Flow - If Then Else Your Way to Glory

> "In shell scripting, every command is a boolean. Success is 0, failure is everything else. Yes, 0 means true. Deal with it." - Unix Philosophy, probably

Welcome to the chapter where your scripts stop being linear lists of commands and start making decisions. Bad decisions, mostly, but decisions nonetheless. It's like giving your script free will, except it's deterministic and you wrote all the options.

## Exit Codes: Where 0 Means Success (Because Unix)

Before we dive into control flow, we need to talk about exit codes. In the shell world, every command returns an exit code. It's like a report card, except there's only pass (0) or fail (everything else).

```bash
# Every command has an exit code
ls /tmp
echo $?  # 0 - success!

ls /directory/that/doesnt/exist
echo $?  # 2 - failure! (ls uses 2 for "not found")

# Make your own exit codes
exit 0   # Success!
exit 1   # Generic failure
exit 127 # Command not found
exit 128 # Invalid argument
exit 130 # Script terminated by Ctrl+C
exit 255 # Exit code out of range (yes, really)
```

### The Exit Code Philosophy

```bash
#!/bin/bash
# understand_exit_codes.sh

# Commands are inherently boolean
grep "pattern" file.txt  # Returns 0 if found, 1 if not found
# This IS the if statement!

if grep -q "error" logfile.txt; then
    echo "Found errors!"
fi

# The shell doesn't care about output, only exit codes
if echo "This always works"; then
    echo "Echo never fails"  # This always runs
fi

# Custom exit codes for your scripts
check_disk_space() {
    local usage=$(df / | tail -1 | awk '{print $5}' | sed 's/%//')
    if [ "$usage" -gt 90 ]; then
        return 1  # Failure
    fi
    return 0  # Success
}

if check_disk_space; then
    echo "Disk space OK"
else
    echo "Disk space critical!"
fi
```

## The If Statement: Making Decisions (Badly)

The if statement in shell is like a bouncer at a club - it checks conditions and decides what happens next.

### Basic If Syntax

```bash
# The basic form
if condition; then
    commands
fi

# With else
if condition; then
    commands_if_true
else
    commands_if_false
fi

# With elif (shell's way of saying "else if")
if condition1; then
    commands1
elif condition2; then
    commands2
elif condition3; then
    commands3
else
    default_commands
fi
```

### The Test Command: Your Conditional Swiss Army Knife

```bash
# These are all equivalent
if test -f "file.txt"; then
    echo "File exists"
fi

if [ -f "file.txt" ]; then      # [ is actually a command!
    echo "File exists"
fi

# The spaces matter! This is wrong:
if [-f "file.txt"]; then  # ERROR: command not found: [-f
    echo "This won't work"
fi

# Advanced (Bash/Zsh only)
if [[ -f "file.txt" ]]; then    # [[ is a keyword, more powerful
    echo "File exists"
fi
```

### File Test Operators: The Interrogation

```bash
#!/bin/bash
# file_detective.sh - Investigate files thoroughly

investigate() {
    local file="$1"

    if [ -e "$file" ]; then
        echo "$file exists!"

        if [ -f "$file" ]; then
            echo "  It's a regular file"
            [ -r "$file" ] && echo "  - Readable"
            [ -w "$file" ] && echo "  - Writable"
            [ -x "$file" ] && echo "  - Executable"
            [ -s "$file" ] && echo "  - Not empty" || echo "  - Empty"
        elif [ -d "$file" ]; then
            echo "  It's a directory"
        elif [ -L "$file" ]; then
            echo "  It's a symbolic link pointing to: $(readlink "$file")"
        elif [ -b "$file" ]; then
            echo "  It's a block device"
        elif [ -c "$file" ]; then
            echo "  It's a character device"
        elif [ -p "$file" ]; then
            echo "  It's a named pipe"
        elif [ -S "$file" ]; then
            echo "  It's a socket"
        fi

        # File age comparisons
        if [ "$file" -nt "/tmp/marker" ]; then
            echo "  Newer than /tmp/marker"
        fi
        if [ "$file" -ot "/tmp/marker" ]; then
            echo "  Older than /tmp/marker"
        fi
    else
        echo "$file does not exist"
    fi
}

investigate "$1"
```

### String Comparisons: The Identity Crisis

```bash
# String equality (POSIX)
if [ "$name" = "Alice" ]; then      # Single = for POSIX
    echo "Hi Alice!"
fi

# String inequality
if [ "$name" != "Bob" ]; then
    echo "You're not Bob"
fi

# Empty/non-empty strings
if [ -z "$var" ]; then
    echo "Variable is empty"
fi

if [ -n "$var" ]; then
    echo "Variable is not empty"
fi

# Bash/Zsh pattern matching
if [[ "$email" == *@*.* ]]; then    # Glob pattern
    echo "Looks like an email"
fi

if [[ "$phone" =~ ^[0-9]{10}$ ]]; then  # Regex
    echo "Valid 10-digit phone number"
fi

# Lexicographic comparison (Bash/Zsh)
if [[ "$a" < "$b" ]]; then
    echo "$a comes before $b alphabetically"
fi
```

### Numeric Comparisons: Math, But Weird

```bash
# Numeric comparisons use different operators than strings!
a=10
b=20

if [ "$a" -eq "$b" ]; then  # Equal
    echo "Equal"
elif [ "$a" -lt "$b" ]; then  # Less than
    echo "$a is less than $b"
elif [ "$a" -gt "$b" ]; then  # Greater than
    echo "$a is greater than $b"
fi

# All numeric operators
[ "$a" -eq "$b" ]  # Equal
[ "$a" -ne "$b" ]  # Not equal
[ "$a" -lt "$b" ]  # Less than
[ "$a" -le "$b" ]  # Less than or equal
[ "$a" -gt "$b" ]  # Greater than
[ "$a" -ge "$b" ]  # Greater than or equal

# Why different operators? Because this would be confusing:
if [ "10" > "9" ]; then  # WRONG! This is lexicographic!
    echo "This doesn't work as expected"
fi
# "10" is lexicographically less than "9" (like in a dictionary)

# Arithmetic conditions (Bash/Zsh)
if (( a > b )); then
    echo "$a is greater than $b"
fi

if (( a + 5 == b - 5 )); then
    echo "Math works here!"
fi
```

## Compound Conditions: Boolean Logic (Shell Style)

### The AND and OR Operators

```bash
# POSIX way: Multiple test commands
if [ -f "file.txt" ] && [ -r "file.txt" ]; then
    echo "File exists and is readable"
fi

if [ "$user" = "admin" ] || [ "$user" = "root" ]; then
    echo "Superuser detected"
fi

# Bash/Zsh way: Inside [[ ]]
if [[ -f "file.txt" && -r "file.txt" ]]; then
    echo "File exists and is readable"
fi

if [[ "$user" == "admin" || "$user" == "root" ]]; then
    echo "Superuser detected"
fi

# Negation
if [ ! -f "file.txt" ]; then
    echo "File doesn't exist"
fi

if ! grep -q "error" log.txt; then
    echo "No errors found"
fi
```

### Complex Conditions: When Simple Won't Do

```bash
#!/bin/bash
# complex_validator.sh

validate_user_input() {
    local input="$1"

    # Multiple validations
    if [[ -z "$input" ]]; then
        echo "Error: Input is empty"
        return 1
    elif [[ ! "$input" =~ ^[a-zA-Z0-9_]+$ ]]; then
        echo "Error: Invalid characters (only alphanumeric and underscore allowed)"
        return 1
    elif [[ ${#input} -lt 3 ]]; then
        echo "Error: Too short (minimum 3 characters)"
        return 1
    elif [[ ${#input} -gt 20 ]]; then
        echo "Error: Too long (maximum 20 characters)"
        return 1
    elif [[ "$input" =~ ^[0-9] ]]; then
        echo "Error: Cannot start with a number"
        return 1
    else
        echo "Input is valid!"
        return 0
    fi
}

# Compound conditions with grouping
if [[ ( "$OS" == "Linux" || "$OS" == "Darwin" ) && "$ARCH" == "x86_64" ]]; then
    echo "Supported platform"
fi

# Nested conditions (but don't go crazy)
if [ -d "$PROJECT_DIR" ]; then
    if [ -f "$PROJECT_DIR/package.json" ]; then
        if command -v npm >/dev/null; then
            echo "Node.js project ready to build"
        else
            echo "npm not found"
        fi
    else
        echo "Not a Node.js project"
    fi
fi
```

## The Case Statement: Switch's Cooler Older Brother

When you have multiple conditions to check against a single variable, `case` is your friend:

```bash
#!/bin/bash
# case_master.sh

# Basic case syntax
case "$variable" in
    pattern1)
        commands1
        ;;
    pattern2|pattern3)  # Multiple patterns
        commands2
        ;;
    *)  # Default case
        default_commands
        ;;
esac

# Real-world example: Option parsing
case "$1" in
    start|START)
        echo "Starting service..."
        start_service
        ;;
    stop|STOP)
        echo "Stopping service..."
        stop_service
        ;;
    restart|RESTART)
        echo "Restarting service..."
        stop_service
        start_service
        ;;
    status|STATUS)
        check_status
        ;;
    -h|--help)
        show_help
        ;;
    "")
        echo "Error: No command provided"
        show_help
        exit 1
        ;;
    *)
        echo "Error: Unknown command '$1'"
        show_help
        exit 1
        ;;
esac

# Pattern matching in case
read -p "Enter file extension: " ext
case "$ext" in
    *.jpg|*.jpeg|*.png|*.gif)
        echo "Image file"
        ;;
    *.mp4|*.avi|*.mkv)
        echo "Video file"
        ;;
    *.mp3|*.wav|*.flac)
        echo "Audio file"
        ;;
    *.txt|*.md|*.log)
        echo "Text file"
        ;;
    *.sh|*.bash|*.zsh)
        echo "Shell script"
        ;;
    *)
        echo "Unknown file type"
        ;;
esac

# Advanced pattern matching
case "$OSTYPE" in
    linux*)
        echo "Linux system"
        ;;
    darwin*)
        echo "macOS system"
        ;;
    msys*|cygwin*|mingw*)
        echo "Windows system (with Unix layer)"
        ;;
    freebsd*)
        echo "FreeBSD system"
        ;;
    *)
        echo "Unknown OS: $OSTYPE"
        ;;
esac
```

## Loops: Round and Round We Go

### The For Loop: Iteration Nation

```bash
#!/bin/bash
# for_loop_mastery.sh

# Basic for loop
for item in apple banana cherry; do
    echo "Fruit: $item"
done

# Loop over command output
for file in $(ls *.txt); do  # Don't actually do this (word splitting issues)
    echo "Processing: $file"
done

# Better: Loop over glob
for file in *.txt; do  # This handles spaces correctly
    [ -e "$file" ] || continue  # Handle no matches
    echo "Processing: $file"
done

# C-style for loop (Bash/Zsh)
for ((i=0; i<10; i++)); do
    echo "Count: $i"
done

# Loop with index
fruits=("apple" "banana" "cherry")
for i in "${!fruits[@]}"; do
    echo "$i: ${fruits[$i]}"
done

# Parallel iteration (sort of)
names=("Alice" "Bob" "Charlie")
ages=(30 25 35)
for i in "${!names[@]}"; do
    echo "${names[$i]} is ${ages[$i]} years old"
done

# Loop over lines in a file (the right way)
while IFS= read -r line; do
    echo "Line: $line"
done < file.txt

# Loop over arguments
for arg in "$@"; do
    echo "Argument: $arg"
done

# Nested loops
for i in {1..3}; do
    for j in {a..c}; do
        echo "Cell: $i$j"
    done
done
```

### The While Loop: Keep Going Until...

```bash
#!/bin/bash
# while_loop_wisdom.sh

# Basic while loop
counter=0
while [ $counter -lt 10 ]; do
    echo "Count: $counter"
    ((counter++))
done

# Read from file
while IFS= read -r line; do
    echo "Processing: $line"
done < input.txt

# Read from command
while IFS= read -r process; do
    echo "Process: $process"
done < <(ps aux)

# Infinite loop with break
while true; do
    read -p "Enter 'quit' to exit: " input
    [ "$input" = "quit" ] && break
    echo "You entered: $input"
done

# While with multiple conditions
while [[ $tries -lt $max_tries && $success == false ]]; do
    if try_operation; then
        success=true
    else
        ((tries++))
        sleep 1
    fi
done

# Menu system
while true; do
    cat << EOF
1. Option One
2. Option Two
3. Exit
EOF
    read -p "Choose: " choice
    case "$choice" in
        1) echo "You chose One" ;;
        2) echo "You chose Two" ;;
        3) break ;;
        *) echo "Invalid choice" ;;
    esac
done
```

### The Until Loop: The Pessimist's While

```bash
#!/bin/bash
# until_loop.sh - For when you expect failure

# Until is while's pessimistic twin
counter=0
until [ $counter -ge 10 ]; do  # Continues until condition is TRUE
    echo "Count: $counter"
    ((counter++))
done

# Wait for a service to be ready
until ping -c1 google.com >/dev/null 2>&1; do
    echo "Waiting for network..."
    sleep 1
done
echo "Network is up!"

# Wait for file to appear
until [ -f "/tmp/ready.flag" ]; do
    echo "Waiting for ready flag..."
    sleep 2
done
echo "System is ready!"

# Retry with timeout
start_time=$(date +%s)
timeout=30

until command_that_might_fail; do
    current_time=$(date +%s)
    elapsed=$((current_time - start_time))

    if [ $elapsed -ge $timeout ]; then
        echo "Timeout reached!"
        exit 1
    fi

    echo "Retrying... ($elapsed seconds elapsed)"
    sleep 2
done
```

### Loop Control: Break, Continue, and General Chaos

```bash
#!/bin/bash
# loop_control.sh

# Break: Exit the loop
for i in {1..10}; do
    if [ $i -eq 5 ]; then
        break  # Stop at 5
    fi
    echo $i
done

# Continue: Skip to next iteration
for file in *; do
    if [[ ! -f "$file" ]]; then
        continue  # Skip non-files
    fi
    echo "Processing file: $file"
done

# Break from nested loops (labeled break)
for i in {1..3}; do
    for j in {1..3}; do
        if [[ $i -eq 2 && $j -eq 2 ]]; then
            break 2  # Break from both loops
        fi
        echo "$i,$j"
    done
done

# Continue with nested loops
for dir in */; do
    for file in "$dir"/*; do
        if [[ ! -f "$file" ]]; then
            continue  # Only skips inner loop
        fi
        if [[ "$file" == *.tmp ]]; then
            continue 2  # Skip to next directory
        fi
        echo "Processing: $file"
    done
done
```

## Select: The Menu Builder

```bash
#!/bin/bash
# select_menu.sh - Interactive menus made easy

# Basic select
PS3="Choose your option: "  # Prompt for select
select option in "Start" "Stop" "Restart" "Quit"; do
    case "$option" in
        Start)
            echo "Starting..."
            ;;
        Stop)
            echo "Stopping..."
            ;;
        Restart)
            echo "Restarting..."
            ;;
        Quit)
            break
            ;;
        *)
            echo "Invalid option"
            ;;
    esac
done

# Select with array
fruits=("Apple" "Banana" "Cherry" "Date")
PS3="Select a fruit: "
select fruit in "${fruits[@]}" "Exit"; do
    if [ "$fruit" = "Exit" ]; then
        break
    elif [ -n "$fruit" ]; then
        echo "You selected: $fruit"
        # REPLY contains the number selected
        echo "That was option #$REPLY"
    else
        echo "Invalid selection"
    fi
done

# Dynamic menu
create_menu() {
    local PS3="$1: "
    shift
    select option in "$@" "Back"; do
        [ "$option" = "Back" ] && break
        [ -n "$option" ] && echo "Selected: $option"
    done
}

create_menu "Choose color" "Red" "Green" "Blue"
```

## Short-Circuit Evaluation: The Lazy Logic

```bash
#!/bin/bash
# short_circuit.sh - Why do more work than necessary?

# AND (&&) - Stops at first false
[ -f "file.txt" ] && echo "File exists"  # Echo only if file exists

# OR (||) - Stops at first true
[ -f "file.txt" ] || echo "File doesn't exist"  # Echo only if file doesn't exist

# Chaining commands
mkdir -p /tmp/mydir && cd /tmp/mydir && echo "Success!" || echo "Failed!"

# Common patterns
# Try-or-die pattern
command || exit 1

# Default value pattern
[ -n "$VAR" ] || VAR="default"

# Conditional execution
[ "$DEBUG" = "true" ] && echo "Debug: Something happened"

# Multiple conditions
[ -f "config.txt" ] && source config.txt && echo "Config loaded" || echo "No config"

# The ternary operator (sort of)
result=$([ $a -gt $b ] && echo "$a" || echo "$b")  # Maximum of a and b

# Guard clauses
validate() {
    [ -n "$1" ] || { echo "Error: No argument"; return 1; }
    [ -f "$1" ] || { echo "Error: File not found"; return 1; }
    [ -r "$1" ] || { echo "Error: File not readable"; return 1; }

    echo "File $1 is valid"
}
```

## Real-World Control Flow Patterns

### The Retry Pattern

```bash
#!/bin/bash
# retry_pattern.sh

retry() {
    local max_attempts=${1:-3}
    local delay=${2:-1}
    local attempt=1

    shift 2  # Remove first two arguments

    until "$@"; do
        if [ $attempt -ge $max_attempts ]; then
            echo "Failed after $max_attempts attempts!" >&2
            return 1
        fi

        echo "Attempt $attempt failed. Retrying in ${delay}s..." >&2
        sleep "$delay"
        ((attempt++))
    done

    echo "Success on attempt $attempt"
    return 0
}

# Usage
retry 5 2 curl -f "https://api.example.com/data"
retry 3 1 ping -c1 google.com
```

### The State Machine Pattern

```bash
#!/bin/bash
# state_machine.sh

STATE="INIT"

while true; do
    case "$STATE" in
        INIT)
            echo "Initializing..."
            if initialize_system; then
                STATE="READY"
            else
                STATE="ERROR"
            fi
            ;;

        READY)
            echo "System ready"
            if start_requested; then
                STATE="RUNNING"
            elif stop_requested; then
                STATE="SHUTDOWN"
            fi
            ;;

        RUNNING)
            echo "Running..."
            if error_detected; then
                STATE="ERROR"
            elif stop_requested; then
                STATE="STOPPING"
            fi
            ;;

        STOPPING)
            echo "Stopping..."
            cleanup
            STATE="SHUTDOWN"
            ;;

        ERROR)
            echo "Error state!"
            if handle_error; then
                STATE="READY"
            else
                STATE="SHUTDOWN"
            fi
            ;;

        SHUTDOWN)
            echo "Shutting down"
            break
            ;;

        *)
            echo "Unknown state: $STATE"
            STATE="ERROR"
            ;;
    esac

    sleep 1
done
```

### The Options Parser Pattern

```bash
#!/bin/bash
# option_parser.sh - Production-ready argument parsing

# Initialize defaults
verbose=false
debug=false
output_file=""
input_files=()

# Parse options
while [[ $# -gt 0 ]]; do
    case "$1" in
        -v|--verbose)
            verbose=true
            shift
            ;;
        -d|--debug)
            debug=true
            verbose=true  # Debug implies verbose
            shift
            ;;
        -o|--output)
            output_file="$2"
            shift 2
            ;;
        -h|--help)
            show_usage
            exit 0
            ;;
        --)  # End of options
            shift
            input_files+=("$@")
            break
            ;;
        -*)
            echo "Unknown option: $1" >&2
            show_usage
            exit 1
            ;;
        *)
            input_files+=("$1")
            shift
            ;;
    esac
done

# Validate required options
if [ ${#input_files[@]} -eq 0 ]; then
    echo "Error: No input files specified" >&2
    exit 1
fi

# Use the options
$verbose && echo "Verbose mode enabled"
$debug && set -x  # Enable command tracing
```

### The Event Loop Pattern

```bash
#!/bin/bash
# event_loop.sh - Async-ish shell scripting

# Event queue
declare -a event_queue

# Add event to queue
emit_event() {
    event_queue+=("$1")
}

# Process events
process_events() {
    while [ ${#event_queue[@]} -gt 0 ]; do
        local event="${event_queue[0]}"
        event_queue=("${event_queue[@]:1}")  # Remove first element

        case "$event" in
            START)
                echo "Handling START event"
                emit_event "INITIALIZED"
                ;;
            INITIALIZED)
                echo "System initialized"
                ;;
            STOP)
                echo "Handling STOP event"
                return 0
                ;;
            *)
                echo "Unknown event: $event"
                ;;
        esac
    done
}

# Main loop
emit_event "START"

while true; do
    process_events

    # Check for new events (from files, network, etc.)
    if [ -f "/tmp/stop_signal" ]; then
        emit_event "STOP"
        rm -f "/tmp/stop_signal"
    fi

    sleep 0.1
done
```

## Control Flow Anti-Patterns (What Not to Do)

### The Pyramid of Doom

```bash
# DON'T DO THIS
if [ -f "file1.txt" ]; then
    if [ -r "file1.txt" ]; then
        if [ -f "file2.txt" ]; then
            if [ -r "file2.txt" ]; then
                if [ -w "output.txt" ]; then
                    # Finally do something
                    cat file1.txt file2.txt > output.txt
                fi
            fi
        fi
    fi
fi

# DO THIS INSTEAD (guard clauses)
[ -f "file1.txt" ] || { echo "file1.txt not found"; exit 1; }
[ -r "file1.txt" ] || { echo "file1.txt not readable"; exit 1; }
[ -f "file2.txt" ] || { echo "file2.txt not found"; exit 1; }
[ -r "file2.txt" ] || { echo "file2.txt not readable"; exit 1; }
[ -w "output.txt" ] || { echo "output.txt not writable"; exit 1; }

cat file1.txt file2.txt > output.txt
```

### The Infinite Loop of Doom

```bash
# DON'T DO THIS
while true; do
    # No break condition!
    process_data
done

# DO THIS INSTEAD
max_iterations=1000
iteration=0

while [ $iteration -lt $max_iterations ]; do
    process_data || break  # Break on error
    ((iteration++))

    # Safety check
    if [ $iteration -ge $max_iterations ]; then
        echo "Warning: Maximum iterations reached!" >&2
        break
    fi
done
```

## Performance Considerations

```bash
#!/bin/bash
# control_flow_performance.sh

# Slow: Multiple test processes
if [ -f "$file" ]; then
    if [ -r "$file" ]; then
        if [ -s "$file" ]; then
            process_file "$file"
        fi
    fi
fi

# Faster: Single test process
if [ -f "$file" ] && [ -r "$file" ] && [ -s "$file" ]; then
    process_file "$file"
fi

# Even faster: Bash [[ ]] (single process)
if [[ -f "$file" && -r "$file" && -s "$file" ]]; then
    process_file "$file"
fi

# Slow: External commands in loops
for i in {1..1000}; do
    echo "$i" | grep "5" >/dev/null && echo "Found 5"
done

# Faster: Built-in pattern matching
for i in {1..1000}; do
    [[ "$i" == *5* ]] && echo "Found 5"
done

# Slow: Repeated command substitutions
for file in *; do
    size=$(stat -f%z "$file" 2>/dev/null || stat -c%s "$file")
    echo "$file: $size"
done

# Faster: Single command, parse output
stat -f"%N %z" * 2>/dev/null || stat -c"%n %s" * | while read name size; do
    echo "$name: $size"
done
```

Control flow: where your scripts learn to think (sort of) and make decisions (badly). Master these concepts, and you'll write scripts that can handle anything. Well, almost anything. OK, some things.

---

*Next Chapter: Functions - Modular Mayhem (Where We Learn That Global Variables Are Evil But We Use Them Anyway)*