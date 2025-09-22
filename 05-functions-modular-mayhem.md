# Chapter 5: Functions - Modular Mayhem

> "Functions in shell are like methods in Java, except there's no encapsulation, everything's global, and return values are suggestions." - A Reformed Java Developer

Welcome to functions, where shell scripting pretends to be a real programming language. It's like object-oriented programming, if objects had no properties, methods had no privacy, and inheritance meant "I copied this from Stack Overflow."

## Function Basics: Define Once, Debug Forever

Functions in shell are reusable chunks of code. Think of them as scripts within scripts, except they share all the same variables and can accidentally destroy everything.

### Function Definition: Three Ways to Say Hello

```bash
# POSIX way (portable)
greet() {
    echo "Hello, $1!"
}

# Bash/Zsh way (with 'function' keyword)
function greet {
    echo "Hello, $1!"
}

# Bash/Zsh way (both keywords, because why not)
function greet() {
    echo "Hello, $1!"
}

# Call the function
greet "World"  # Output: Hello, World!
```

### Function Arguments: The Positional Parameter Parade

```bash
#!/bin/bash
# function_arguments.sh - Where $1 means something different

describe_arguments() {
    echo "Function name: ${FUNCNAME[0]}"  # Bash-specific
    echo "Number of arguments: $#"
    echo "All arguments: $@"
    echo "First argument: ${1:-none}"
    echo "Second argument: ${2:-none}"
    echo "Tenth argument: ${10:-none}"  # Need braces for double digits!

    # Iterate over all arguments
    local count=1
    for arg in "$@"; do
        echo "  Arg $count: $arg"
        ((count++))
    done
}

# Different ways to pass arguments
describe_arguments "one" "two" "three"
describe_arguments "single argument with spaces"
describe_arguments  # No arguments

# Using shift to process arguments
process_options() {
    while [ $# -gt 0 ]; do
        case "$1" in
            -v|--verbose)
                echo "Verbose mode enabled"
                shift
                ;;
            -f|--file)
                echo "File: $2"
                shift 2
                ;;
            *)
                echo "Unknown option: $1"
                shift
                ;;
        esac
    done
}

process_options -v -f "data.txt" --unknown
```

## Return Values: The Exit Code Deception

Functions in shell don't return values like normal languages. They return exit codes (0-255), and everything else is a hack.

### The Return Statement: Numbers Only

```bash
#!/bin/bash
# return_values.sh - The art of numeric disappointment

# Return only handles 0-255
check_even() {
    local num=$1
    if (( num % 2 == 0 )); then
        return 0  # Success (true)
    else
        return 1  # Failure (false)
    fi
}

# Using the return value
if check_even 4; then
    echo "4 is even"
fi

# Capture the return code
check_even 5
result=$?
echo "Return code for 5: $result"  # 1 (odd)

# What happens with large numbers?
return_big_number() {
    return 256  # Wraps around to 0!
}

return_big_number
echo "256 becomes: $?"  # 0

return_negative() {
    return -1  # Becomes 255
}

return_negative
echo "-1 becomes: $?"  # 255
```

### Returning Strings: The Echo Hack

```bash
#!/bin/bash
# string_returns.sh - How to actually return data

# Method 1: Echo and command substitution
get_username() {
    local uid=$1
    # Echo is the "return" for strings
    echo "user_$uid"
}

username=$(get_username 1001)
echo "Username: $username"

# Method 2: Global variable (eww, but common)
RESULT=""  # Global result variable

calculate_something() {
    local input=$1
    # Modify global variable
    RESULT=$((input * 2))
}

calculate_something 21
echo "Result: $RESULT"  # 42

# Method 3: Name reference (Bash 4.3+)
get_data() {
    local -n return_var=$1  # Name reference
    return_var="Some data"
}

get_data my_data
echo "Got: $my_data"

# Method 4: Write to file descriptor
get_multiline() {
    cat >&3 << EOF
Line 1
Line 2
Line 3
EOF
}

exec 3< <(get_multiline)
while read -u 3 line; do
    echo "Read: $line"
done
exec 3<&-
```

## Variable Scope: The Global Catastrophe

By default, all variables in shell functions are global. This is as dangerous as it sounds.

### Local Variables: Damage Control

```bash
#!/bin/bash
# variable_scope.sh - Containing the chaos

name="Global Alice"

change_name_global() {
    name="Function Bob"  # Changes global!
}

change_name_local() {
    local name="Local Charlie"  # Only exists in function
    echo "Inside function: $name"
}

echo "Before: $name"  # Global Alice
change_name_global
echo "After global function: $name"  # Function Bob
change_name_local  # Inside function: Local Charlie
echo "After local function: $name"  # Function Bob (unchanged)

# Local with same patterns as declare
process_data() {
    local -r readonly_var="Can't change"  # Readonly local
    local -i counter=0  # Integer local
    local -a array=()  # Array local
    local -A hash=()  # Associative array local (Bash 4+)

    # Local captures the exit code!
    local result=$(command_that_might_fail)
    local exit_code=$?  # Capture immediately

    if [ $exit_code -ne 0 ]; then
        echo "Command failed with code $exit_code"
        return $exit_code
    fi
}

# The local trap
broken_function() {
    # This doesn't work as expected!
    local var="$(false)"  # local succeeds, masking the failure
    echo $?  # 0 (local succeeded)
}

# Better pattern
better_function() {
    local var
    var="$(false)"  # Now we can check the exit code
    if [ $? -ne 0 ]; then
        echo "Command failed"
        return 1
    fi
}
```

### Dynamic Scoping: The Mind Bender

```bash
#!/bin/bash
# dynamic_scope.sh - Where variables get confusing

var="global"

func1() {
    local var="func1"
    func2
}

func2() {
    echo "func2 sees: $var"  # What does this print?
}

func2  # Prints: global
func1  # Prints: func1 (!!!)

# Dynamic scoping means local variables are visible to called functions
outer() {
    local secret="my password"
    inner
}

inner() {
    echo "I can see: $secret"  # This works!
}

outer  # I can see: my password

# This is why you should always use local
```

## Function Libraries: Code Reuse Done Right(ish)

### Creating a Library

```bash
#!/bin/bash
# lib/utils.sh - Reusable function library

# Guard against multiple inclusion
[ -n "$_UTILS_LOADED" ] && return
_UTILS_LOADED=1

# Logging functions
log_info() {
    echo "[INFO] $(date '+%Y-%m-%d %H:%M:%S') - $*" >&2
}

log_error() {
    echo "[ERROR] $(date '+%Y-%m-%d %H:%M:%S') - $*" >&2
}

log_debug() {
    [ "${DEBUG:-0}" = "1" ] && echo "[DEBUG] $(date '+%Y-%m-%d %H:%M:%S') - $*" >&2
}

# Validation functions
is_number() {
    [[ "$1" =~ ^-?[0-9]+(\.[0-9]+)?$ ]]
}

is_email() {
    [[ "$1" =~ ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$ ]]
}

is_url() {
    [[ "$1" =~ ^https?://[a-zA-Z0-9.-]+(:[0-9]+)?(/.*)?$ ]]
}

# File operations
backup_file() {
    local file=$1
    local backup="${file}.bak.$(date +%Y%m%d_%H%M%S)"

    if [ -f "$file" ]; then
        cp "$file" "$backup" && echo "$backup"
    else
        return 1
    fi
}

safe_rm() {
    local trash_dir="${HOME}/.trash"
    mkdir -p "$trash_dir"

    for file in "$@"; do
        if [ -e "$file" ]; then
            mv "$file" "$trash_dir/$(basename "$file").$(date +%s)"
            echo "Moved $file to trash"
        fi
    done
}

# String operations
trim() {
    local var="$*"
    var="${var#"${var%%[![:space:]]*}"}"  # Remove leading spaces
    var="${var%"${var##*[![:space:]]}"}"  # Remove trailing spaces
    echo "$var"
}

join_by() {
    local delimiter="$1"
    shift
    local first="$1"
    shift
    printf "%s" "$first" "${@/#/$delimiter}"
}

# System checks
command_exists() {
    command -v "$1" >/dev/null 2>&1
}

is_root() {
    [ "$EUID" -eq 0 ]
}

is_macos() {
    [[ "$OSTYPE" == darwin* ]]
}

is_linux() {
    [[ "$OSTYPE" == linux* ]]
}
```

### Using the Library

```bash
#!/bin/bash
# main_script.sh - Using the library

# Source the library
source lib/utils.sh || { echo "Failed to load utils"; exit 1; }

# Now use the functions
log_info "Script started"

if is_root; then
    log_error "Don't run as root!"
    exit 1
fi

if command_exists docker; then
    log_info "Docker is installed"
else
    log_error "Docker not found"
fi

# Validate input
email="user@example.com"
if is_email "$email"; then
    log_info "Valid email: $email"
fi

# Backup before modifying
if backup_file "important.conf"; then
    log_info "Backup created"
fi

DEBUG=1 log_debug "This only shows in debug mode"
```

## Advanced Function Patterns

### Recursive Functions: Stack Overflow Incoming

```bash
#!/bin/bash
# recursion.sh - Functions calling themselves

# Factorial (classic recursion)
factorial() {
    local n=$1
    if [ $n -le 1 ]; then
        echo 1
    else
        echo $(( n * $(factorial $((n - 1))) ))
    fi
}

echo "5! = $(factorial 5)"  # 120

# Directory tree walker
walk_tree() {
    local dir="${1:-.}"
    local indent="${2:-}"

    echo "${indent}$(basename "$dir")/"

    for item in "$dir"/*; do
        [ -e "$item" ] || continue

        if [ -d "$item" ]; then
            walk_tree "$item" "${indent}  "
        else
            echo "${indent}  $(basename "$item")"
        fi
    done
}

walk_tree "/tmp"

# Fibonacci with memoization
declare -A fib_cache

fibonacci() {
    local n=$1

    # Check cache
    if [ -n "${fib_cache[$n]}" ]; then
        echo "${fib_cache[$n]}"
        return
    fi

    # Base cases
    if [ $n -le 1 ]; then
        echo $n
        return
    fi

    # Recursive calculation
    local result=$(( $(fibonacci $((n-1))) + $(fibonacci $((n-2))) ))
    fib_cache[$n]=$result
    echo $result
}

for i in {0..10}; do
    echo "fib($i) = $(fibonacci $i)"
done
```

### Function Pointers: Yes, Really

```bash
#!/bin/bash
# function_pointers.sh - Indirect function calls

# Define some operations
add() { echo $(($1 + $2)); }
subtract() { echo $(($1 - $2)); }
multiply() { echo $(($1 * $2)); }
divide() {
    [ $2 -eq 0 ] && { echo "Division by zero!"; return 1; }
    echo $(($1 / $2))
}

# Function that takes a function name
calculate() {
    local operation=$1
    local a=$2
    local b=$3

    # Call the function by name
    $operation "$a" "$b"
}

# Usage
calculate add 10 5       # 15
calculate multiply 4 7   # 28

# Store function names in array
operations=(add subtract multiply divide)

for op in "${operations[@]}"; do
    echo "$op 10 3 = $(calculate "$op" 10 3)"
done

# Map of functions
declare -A math_ops=(
    ["+"]="add"
    ["-"]="subtract"
    ["*"]="multiply"
    ["/"]="divide"
)

# Calculator
calc() {
    local expr="$1"
    if [[ "$expr" =~ ^([0-9]+)([+\-*/])([0-9]+)$ ]]; then
        local a="${BASH_REMATCH[1]}"
        local op="${BASH_REMATCH[2]}"
        local b="${BASH_REMATCH[3]}"

        local func="${math_ops[$op]}"
        $func "$a" "$b"
    else
        echo "Invalid expression"
        return 1
    fi
}

calc "10+5"   # 15
calc "20-8"   # 12
calc "6*7"    # 42
```

### Closures: Sort Of

```bash
#!/bin/bash
# closures.sh - Functions that return functions (kind of)

# Create a multiplier function
make_multiplier() {
    local factor=$1

    # Define function with captured variable
    eval "multiply_by_${factor}() { echo \$(( \$1 * $factor )); }"
}

# Create specialized functions
make_multiplier 2
make_multiplier 10

# Use them
echo "5 * 2 = $(multiply_by_2 5)"    # 10
echo "5 * 10 = $(multiply_by_10 5)"  # 50

# Counter factory
make_counter() {
    local name=$1
    local count=0

    eval "
    ${name}_increment() {
        ((${name}_count++))
        echo \$${name}_count
    }
    ${name}_decrement() {
        ((${name}_count--))
        echo \$${name}_count
    }
    ${name}_reset() {
        ${name}_count=0
        echo 0
    }
    "

    # Initialize counter variable
    eval "${name}_count=0"
}

# Create counters
make_counter "clicks"
make_counter "views"

# Use them
clicks_increment  # 1
clicks_increment  # 2
views_increment   # 1
clicks_reset      # 0
```

### Decorators: Function Wrappers

```bash
#!/bin/bash
# decorators.sh - Wrapping functions with extra behavior

# Timer decorator
timed() {
    local func=$1
    shift

    local start=$(date +%s%N)
    $func "$@"
    local result=$?
    local end=$(date +%s%N)

    local elapsed=$(( (end - start) / 1000000 ))
    echo "[TIMER] $func took ${elapsed}ms" >&2

    return $result
}

# Retry decorator
with_retry() {
    local max_attempts=3
    local func=$1
    shift

    local attempt=1
    while [ $attempt -le $max_attempts ]; do
        if $func "$@"; then
            return 0
        fi

        echo "[RETRY] Attempt $attempt failed" >&2
        ((attempt++))
        sleep 1
    done

    echo "[RETRY] All attempts failed" >&2
    return 1
}

# Logging decorator
logged() {
    local func=$1
    shift

    echo "[LOG] Calling $func with args: $*" >&2
    $func "$@"
    local result=$?
    echo "[LOG] $func returned: $result" >&2

    return $result
}

# Example function to decorate
slow_function() {
    sleep 1
    echo "Done!"
}

flaky_function() {
    # Randomly fail
    [ $((RANDOM % 3)) -eq 0 ]
}

# Use decorators
timed slow_function
with_retry flaky_function
logged slow_function

# Chain decorators
timed logged slow_function
```

## Function Best Practices

### Input Validation: Trust No One

```bash
#!/bin/bash
# validation.sh - Defensive programming

process_file() {
    # Validate argument count
    if [ $# -ne 1 ]; then
        echo "Usage: process_file <filename>" >&2
        return 1
    fi

    local file=$1

    # Validate file exists
    if [ ! -f "$file" ]; then
        echo "Error: File '$file' not found" >&2
        return 1
    fi

    # Validate file is readable
    if [ ! -r "$file" ]; then
        echo "Error: Cannot read file '$file'" >&2
        return 1
    fi

    # Validate file is not empty
    if [ ! -s "$file" ]; then
        echo "Warning: File '$file' is empty" >&2
    fi

    # Process the file
    echo "Processing $file..."
    # ... actual processing ...
}

# Validate numeric input
calculate_percentage() {
    local value=${1:?Error: value required}
    local total=${2:?Error: total required}

    # Validate numbers
    if ! [[ "$value" =~ ^[0-9]+$ ]]; then
        echo "Error: value must be a number" >&2
        return 1
    fi

    if ! [[ "$total" =~ ^[0-9]+$ ]]; then
        echo "Error: total must be a number" >&2
        return 1
    fi

    # Validate total is not zero
    if [ "$total" -eq 0 ]; then
        echo "Error: total cannot be zero" >&2
        return 1
    fi

    # Calculate
    echo $(( (value * 100) / total ))
}
```

### Error Handling: Expect the Worst

```bash
#!/bin/bash
# error_handling.sh - Graceful failure

# Set error handling for entire script
set -euo pipefail

# Error handler function
error_handler() {
    local line_no=$1
    local exit_code=$2
    local bash_lineno=$3
    local last_command=$4

    echo "Error occurred:" >&2
    echo "  Line: $line_no" >&2
    echo "  Exit code: $exit_code" >&2
    echo "  Command: $last_command" >&2
    echo "  Function: ${FUNCNAME[1]}" >&2

    # Cleanup
    cleanup

    exit $exit_code
}

# Set trap
trap 'error_handler $LINENO $? $BASH_LINENO "$BASH_COMMAND"' ERR

# Cleanup function
cleanup() {
    echo "Cleaning up..."
    rm -f /tmp/tempfile.$$
    # Kill background jobs
    jobs -p | xargs -r kill 2>/dev/null || true
}

# Also clean up on normal exit
trap cleanup EXIT

# Function with proper error handling
risky_operation() {
    local temp_file="/tmp/risky.$$"

    # Create temp file
    if ! touch "$temp_file"; then
        echo "Failed to create temp file" >&2
        return 1
    fi

    # Use temp file
    if ! some_command > "$temp_file"; then
        rm -f "$temp_file"
        echo "Command failed" >&2
        return 1
    fi

    # Process results
    if ! process_results < "$temp_file"; then
        rm -f "$temp_file"
        echo "Processing failed" >&2
        return 1
    fi

    # Cleanup
    rm -f "$temp_file"
    return 0
}

# Alternative: Using local exit handling
safer_operation() {
    local temp_file="/tmp/safer.$$"
    local success=false

    # Ensure cleanup happens
    {
        touch "$temp_file" &&
        some_command > "$temp_file" &&
        process_results < "$temp_file" &&
        success=true
    } || true

    # Always cleanup
    rm -f "$temp_file"

    # Return status
    [ "$success" = true ]
}
```

### Documentation: Future You Will Thank You

```bash
#!/bin/bash
# documented_functions.sh - Self-documenting code

# Function: calculate_disk_usage
# Description: Calculate disk usage for a directory
# Arguments:
#   $1 - Directory path (required)
#   $2 - Unit (optional): 'k', 'm', 'g' (default: 'h' for human-readable)
# Returns:
#   0 on success, 1 on error
# Output:
#   Disk usage in specified unit
# Example:
#   calculate_disk_usage /home/user m
calculate_disk_usage() {
    local dir="${1:?Error: Directory required}"
    local unit="${2:-h}"

    if [ ! -d "$dir" ]; then
        echo "Error: '$dir' is not a directory" >&2
        return 1
    fi

    case "$unit" in
        k) du -sk "$dir" | cut -f1 ;;
        m) du -sm "$dir" | cut -f1 ;;
        g) du -sg "$dir" | cut -f1 ;;
        h) du -sh "$dir" | cut -f1 ;;
        *)
            echo "Error: Invalid unit '$unit'" >&2
            return 1
            ;;
    esac
}

# Self-documenting function using heredoc
show_help() {
    cat << 'EOF'
Usage: script.sh [OPTIONS] FILE...

Options:
    -h, --help      Show this help message
    -v, --verbose   Enable verbose output
    -d, --debug     Enable debug mode
    -f, --file FILE Process specified file

Functions available:
    calculate_disk_usage DIR [UNIT]  Calculate disk usage
    process_file FILE                Process a file
    show_help                        Show this help

Examples:
    script.sh -v file.txt
    script.sh --debug -f config.ini

EOF
}

# Generate documentation from functions
generate_docs() {
    echo "Available functions:"
    echo

    # List all functions
    declare -F | while read -r _ _ func; do
        # Skip internal functions
        [[ "$func" == _* ]] && continue

        echo "## $func"

        # Try to extract description from comments
        grep -B5 "^${func}()" "$0" | grep "^#" | sed 's/^# */  /'

        echo
    done
}
```

## Performance Optimization

### Avoiding Subshells

```bash
#!/bin/bash
# subshell_performance.sh - Subshells are slow

# Slow: Creates subshell for each iteration
count=0
cat file.txt | while read line; do
    ((count++))  # This happens in a subshell!
done
echo "Count: $count"  # Still 0!

# Fast: No subshell
count=0
while read line; do
    ((count++))
done < file.txt
echo "Count: $count"  # Correct count

# Slow: Command substitution in loop
for i in {1..1000}; do
    result=$(echo "$i * 2" | bc)
done

# Fast: Arithmetic expansion
for i in {1..1000}; do
    result=$((i * 2))
done

# Slow: Multiple command substitutions
get_info() {
    local user=$(whoami)
    local host=$(hostname)
    local date=$(date)
    echo "$user@$host - $date"
}

# Fast: Single command substitution
get_info_fast() {
    echo "$(whoami)@$(hostname) - $(date)"
}

# Even faster: No substitution
get_info_faster() {
    printf "%s@%s - %s\n" "$USER" "$HOSTNAME" "$(date)"
}
```

### Memoization: Cache Everything

```bash
#!/bin/bash
# memoization.sh - Remember expensive calculations

# Cache for expensive operations
declare -A cache

# Expensive function
expensive_calculation() {
    local input=$1

    # Check cache
    if [ -n "${cache[$input]}" ]; then
        echo "${cache[$input]}"
        return
    fi

    # Simulate expensive operation
    sleep 1
    local result=$((input * input))

    # Store in cache
    cache[$input]=$result
    echo "$result"
}

# First call is slow
time echo "Result: $(expensive_calculation 5)"

# Second call is instant
time echo "Result: $(expensive_calculation 5)"

# Cache with TTL (time to live)
declare -A cache_values
declare -A cache_times

cached_fetch() {
    local key=$1
    local ttl=${2:-60}  # Default 60 seconds
    local now=$(date +%s)

    # Check if cached and not expired
    if [ -n "${cache_times[$key]}" ]; then
        local age=$((now - cache_times[$key]))
        if [ $age -lt $ttl ]; then
            echo "${cache_values[$key]}"
            return
        fi
    fi

    # Fetch new value
    local value=$(fetch_from_api "$key")

    # Update cache
    cache_values[$key]="$value"
    cache_times[$key]=$now

    echo "$value"
}
```

## Testing Functions

```bash
#!/bin/bash
# function_tests.sh - Unit testing for shell functions

# Source the functions to test
source ./my_functions.sh

# Test framework
tests_run=0
tests_passed=0
tests_failed=0

assert_equals() {
    local expected=$1
    local actual=$2
    local message=${3:-""}

    ((tests_run++))

    if [ "$expected" = "$actual" ]; then
        ((tests_passed++))
        echo "✓ $message"
    else
        ((tests_failed++))
        echo "✗ $message"
        echo "  Expected: '$expected'"
        echo "  Actual: '$actual'"
    fi
}

assert_true() {
    local command="$1"
    local message=${2:-"$command"}

    ((tests_run++))

    if eval "$command"; then
        ((tests_passed++))
        echo "✓ $message"
    else
        ((tests_failed++))
        echo "✗ $message"
    fi
}

assert_false() {
    local command="$1"
    local message=${2:-"not $command"}

    ((tests_run++))

    if ! eval "$command"; then
        ((tests_passed++))
        echo "✓ $message"
    else
        ((tests_failed++))
        echo "✗ $message"
    fi
}

# Run tests
test_addition() {
    local result=$(add 2 3)
    assert_equals "5" "$result" "add(2, 3) should equal 5"
}

test_validation() {
    assert_true "is_number 42" "42 should be a number"
    assert_false "is_number abc" "abc should not be a number"
    assert_true "is_email user@example.com" "Valid email"
    assert_false "is_email invalid" "Invalid email"
}

test_file_operations() {
    # Setup
    echo "test" > /tmp/test_file.txt

    # Test
    assert_true "[ -f /tmp/test_file.txt ]" "Test file exists"

    local backup=$(backup_file /tmp/test_file.txt)
    assert_true "[ -f '$backup' ]" "Backup created"

    # Cleanup
    rm -f /tmp/test_file.txt "$backup"
}

# Run all tests
echo "Running tests..."
test_addition
test_validation
test_file_operations

# Report
echo
echo "Tests run: $tests_run"
echo "Passed: $tests_passed"
echo "Failed: $tests_failed"

[ $tests_failed -eq 0 ] && exit 0 || exit 1
```

Functions: they're like methods, but with more side effects and less predictability. Master them, and you can write maintainable shell scripts. Abuse them, and you'll create unmaintainable spaghetti that makes PHP look structured.

---

*Next Chapter: Bash - The Default Champion (Where We Discover Arrays That Actually Work and Strings That Know They're Strings)*