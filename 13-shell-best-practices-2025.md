# Chapter 13: Shell Scripting Best Practices 2025

> "We've learned from 50 years of shell scripting mistakes. We just choose to keep making new ones." - Every DevOps Team Lead

After decades of shell scripts taking down production servers, deleting important files, and creating security holes large enough to drive a truck through, we've learned some things. This chapter is the distilled wisdom of countless post-mortems, late-night debugging sessions, and "it worked on my machine" incidents.

## The Golden Rules of Shell Scripting

### Rule 1: Always Use Strict Mode

```bash
#!/usr/bin/env bash
# The holy trinity of shell script safety

set -euo pipefail
# -e: Exit on error
# -u: Exit on undefined variable
# -o pipefail: Exit on pipe failure

# Even better: The nuclear option
set -Eeuo pipefail
# -E: ERR trap inherits

# For debugging
set -x  # Print commands as they execute

# The Zsh equivalent
#!/usr/bin/env zsh
setopt ERR_EXIT
setopt PIPE_FAIL
setopt NO_UNSET

# Function to explain what went wrong
err_handler() {
    echo "Error on line ${1}: Command '${2}' exited with status ${3}" >&2
    # Print call stack
    local frame=0
    while caller $frame; do
        ((frame++))
    done | while read line func file; do
        echo "  at $func ($file:$line)" >&2
    done
    exit "${3}"
}

# Set up error handling
trap 'err_handler ${LINENO} "${BASH_COMMAND}" $?' ERR

# Example of why this matters
bad_function() {
    rm -rf $UNDEFINED_VAR/*  # Without -u, this becomes rm -rf /*
}

# With strict mode, this fails safely
```

### Rule 2: Quote Everything, Trust Nothing

```bash
#!/usr/bin/env bash
# quote_everything.sh - Paranoia saves lives

# WRONG - Word splitting and globbing will ruin your day
file=$1
cp $file $file.bak

# RIGHT - Always quote variables
file="$1"
cp "$file" "$file.bak"

# WRONG - Command substitution without quotes
files=$(ls *.txt)
for file in $files; do  # Breaks on spaces
    process $file
done

# RIGHT - Quote and use arrays
files=(*.txt)
for file in "${files[@]}"; do
    process "$file"
done

# WRONG - Assuming input is safe
user_input=$1
eval "echo $user_input"  # Code injection!

# RIGHT - Never use eval with user input
user_input="$1"
printf '%s\n' "$user_input"

# The "quote everything" function
safe_execute() {
    local cmd=$1
    shift

    # Build command with proper quoting
    local quoted_args=()
    for arg in "$@"; do
        quoted_args+=("$(printf '%q' "$arg")")
    done

    "$cmd" "${quoted_args[@]}"
}

# Special cases that need quotes
[[ -n "$var" ]]           # Always quote in [[ ]]
[ -n "$var" ]             # Definitely quote in [ ]
case "$var" in            # Quote in case
echo "${array[@]}"        # Quote array expansion
find . -name "$pattern"   # Quote patterns

# When NOT to quote (rare!)
[[ $var =~ ^[0-9]+$ ]]    # Regex pattern (don't quote RHS)
[[ $var == *.txt ]]       # Glob pattern (don't quote RHS)
```

### Rule 3: Validate Everything

```bash
#!/usr/bin/env bash
# validation.sh - Trust but verify (actually, don't trust)

# Validate argument count
if [[ $# -lt 2 ]]; then
    cat >&2 << EOF
Usage: $(basename "$0") <input_file> <output_file>

Arguments:
    input_file   File to process
    output_file  Where to save results

Example:
    $(basename "$0") data.csv results.txt
EOF
    exit 1
fi

# Validate file existence
validate_input_file() {
    local file="$1"

    [[ -e "$file" ]] || die "File does not exist: $file"
    [[ -f "$file" ]] || die "Not a regular file: $file"
    [[ -r "$file" ]] || die "Cannot read file: $file"
    [[ -s "$file" ]] || warn "File is empty: $file"
}

# Validate output location
validate_output_file() {
    local file="$1"
    local dir=$(dirname "$file")

    [[ -d "$dir" ]] || die "Directory does not exist: $dir"
    [[ -w "$dir" ]] || die "Cannot write to directory: $dir"

    if [[ -e "$file" ]]; then
        read -p "File exists. Overwrite? [y/N] " -n 1 -r
        echo
        [[ $REPLY =~ ^[Yy]$ ]] || exit 0
    fi
}

# Validate commands exist
require_commands() {
    local missing=()

    for cmd in "$@"; do
        if ! command -v "$cmd" &>/dev/null; then
            missing+=("$cmd")
        fi
    done

    if [[ ${#missing[@]} -gt 0 ]]; then
        die "Required commands not found: ${missing[*]}"
    fi
}

# Validate environment
validate_environment() {
    # Check required environment variables
    : "${REQUIRED_VAR:?Error: REQUIRED_VAR not set}"
    : "${API_KEY:?Error: API_KEY not set}"

    # Check system resources
    local available_mem=$(free -m | awk '/^Mem:/{print $7}')
    (( available_mem > 1024 )) || die "Insufficient memory"

    # Check disk space
    local available_disk=$(df . | awk 'NR==2 {print $4}')
    (( available_disk > 1048576 )) || die "Insufficient disk space"
}

# Validate data format
validate_json() {
    local file="$1"
    jq empty "$file" 2>/dev/null || die "Invalid JSON: $file"
}

validate_email() {
    local email="$1"
    local regex='^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    [[ $email =~ $regex ]] || die "Invalid email: $email"
}

# Main validation
require_commands jq curl git
validate_environment
validate_input_file "$1"
validate_output_file "$2"
```

## Error Handling: Expect Failure

### Proper Error Messages

```bash
#!/usr/bin/env bash
# error_handling.sh - Fail gracefully, fail informatively

# Color codes for better visibility
readonly RED='\033[0;31m'
readonly YELLOW='\033[1;33m'
readonly GREEN='\033[0;32m'
readonly NC='\033[0m' # No Color

# Logging functions
log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $*" | tee -a "${LOG_FILE:-/dev/null}"
}

error() {
    echo -e "${RED}[ERROR]${NC} $*" >&2
    log "ERROR: $*"
}

warn() {
    echo -e "${YELLOW}[WARN]${NC} $*" >&2
    log "WARN: $*"
}

info() {
    echo -e "${GREEN}[INFO]${NC} $*"
    log "INFO: $*"
}

debug() {
    [[ "${DEBUG:-0}" == "1" ]] && echo "[DEBUG] $*" >&2
}

die() {
    error "$1"
    exit "${2:-1}"
}

# Retry mechanism with exponential backoff
retry() {
    local max_attempts="${1:-3}"
    local delay="${2:-1}"
    local max_delay="${3:-30}"
    shift 3

    local attempt=1
    while [[ $attempt -le $max_attempts ]]; do
        info "Attempt $attempt of $max_attempts"

        if "$@"; then
            return 0
        fi

        if [[ $attempt -lt $max_attempts ]]; then
            warn "Command failed, retrying in ${delay}s..."
            sleep "$delay"
            delay=$((delay * 2))
            [[ $delay -gt $max_delay ]] && delay=$max_delay
        fi

        ((attempt++))
    done

    error "Command failed after $max_attempts attempts"
    return 1
}

# Usage
retry 5 2 60 curl -f "https://api.example.com/data"

# Cleanup on exit
cleanup() {
    local exit_code=$?

    # Remove temporary files
    [[ -n "${TEMP_DIR:-}" ]] && rm -rf "$TEMP_DIR"

    # Kill background processes
    [[ -n "${BG_PID:-}" ]] && kill "$BG_PID" 2>/dev/null

    # Log exit
    if [[ $exit_code -eq 0 ]]; then
        info "Script completed successfully"
    else
        error "Script failed with exit code $exit_code"
    fi

    exit $exit_code
}

trap cleanup EXIT INT TERM

# Timeout wrapper
timeout_wrapper() {
    local timeout="${1:-30}"
    shift

    if command -v timeout &>/dev/null; then
        timeout "$timeout" "$@"
    else
        # Fallback for systems without timeout
        "$@" &
        local pid=$!

        (
            sleep "$timeout"
            kill -TERM "$pid" 2>/dev/null
        ) &

        local watchdog=$!

        if wait "$pid"; then
            kill "$watchdog" 2>/dev/null
            return 0
        else
            return 1
        fi
    fi
}
```

## Code Organization: Modular and Maintainable

### Project Structure

```bash
#!/usr/bin/env bash
# project_structure.sh - How to organize shell projects

# Recommended structure:
# project/
# ├── bin/              # Main executables
# │   └── myapp
# ├── lib/              # Shared libraries
# │   ├── common.sh
# │   ├── logging.sh
# │   └── validation.sh
# ├── conf/             # Configuration files
# │   ├── config.sh
# │   └── config.json
# ├── tests/            # Test scripts
# │   ├── unit/
# │   └── integration/
# ├── docs/             # Documentation
# │   └── README.md
# ├── scripts/          # Utility scripts
# │   ├── install.sh
# │   └── uninstall.sh
# └── Makefile          # Build automation

# Main script template
#!/usr/bin/env bash

set -euo pipefail

# Script metadata
readonly SCRIPT_NAME=$(basename "${BASH_SOURCE[0]}")
readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly SCRIPT_VERSION="1.0.0"

# Source libraries
# shellcheck source=../lib/common.sh
source "${SCRIPT_DIR}/../lib/common.sh"
# shellcheck source=../lib/logging.sh
source "${SCRIPT_DIR}/../lib/logging.sh"

# Configuration
readonly CONFIG_FILE="${CONFIG_FILE:-${SCRIPT_DIR}/../conf/config.sh}"
[[ -f "$CONFIG_FILE" ]] && source "$CONFIG_FILE"

# Default values
: "${DEBUG:=0}"
: "${VERBOSE:=0}"
: "${DRY_RUN:=0}"

# Library file template (lib/common.sh)
# shellcheck shell=bash

# Guard against multiple inclusion
[[ -n "${_COMMON_SH_LOADED:-}" ]] && return
readonly _COMMON_SH_LOADED=1

# Library functions
lib::common::function() {
    local arg="${1:-default}"
    echo "Library function: $arg"
}

# Export functions
export -f lib::common::function
```

### Function Design Patterns

```bash
#!/usr/bin/env bash
# function_patterns.sh - Writing good functions

# Pure function (no side effects)
calculate_sum() {
    local -r num1="$1"
    local -r num2="$2"

    echo $((num1 + num2))
}

# Function with error handling
safe_divide() {
    local -r dividend="${1:?Error: dividend required}"
    local -r divisor="${2:?Error: divisor required}"

    if [[ $divisor -eq 0 ]]; then
        error "Division by zero"
        return 1
    fi

    echo $((dividend / divisor))
}

# Function with options
process_file() {
    local file=""
    local verbose=0
    local backup=0

    # Parse options
    while [[ $# -gt 0 ]]; do
        case $1 in
            -v|--verbose)
                verbose=1
                shift
                ;;
            -b|--backup)
                backup=1
                shift
                ;;
            -*)
                error "Unknown option: $1"
                return 1
                ;;
            *)
                file="$1"
                shift
                ;;
        esac
    done

    [[ -z "$file" ]] && die "No file specified"

    [[ $backup -eq 1 ]] && cp "$file" "$file.bak"
    [[ $verbose -eq 1 ]] && info "Processing $file"

    # Process file...
}

# Namespace pattern
namespace::function::name() {
    echo "Namespaced function"
}

# Factory pattern
create_handler() {
    local type="$1"

    case "$type" in
        json)
            echo "handle_json"
            ;;
        xml)
            echo "handle_xml"
            ;;
        csv)
            echo "handle_csv"
            ;;
        *)
            die "Unknown type: $type"
            ;;
    esac
}

# Usage
handler=$(create_handler "json")
$handler "data.json"

# Dependency injection
process_with_handler() {
    local data="$1"
    local handler="${2:-default_handler}"

    $handler "$data"
}
```

## Testing: Yes, Shell Scripts Need Tests

### Unit Testing Framework

```bash
#!/usr/bin/env bash
# test_framework.sh - Testing shell scripts

# Simple test framework
test_count=0
passed_count=0
failed_count=0

assert_equals() {
    local expected="$1"
    local actual="$2"
    local message="${3:-}"

    ((test_count++))

    if [[ "$expected" == "$actual" ]]; then
        ((passed_count++))
        echo -e "${GREEN}✓${NC} $message"
    else
        ((failed_count++))
        echo -e "${RED}✗${NC} $message"
        echo "  Expected: '$expected'"
        echo "  Actual:   '$actual'"
    fi
}

assert_true() {
    local command="$1"
    local message="${2:-$1}"

    ((test_count++))

    if eval "$command"; then
        ((passed_count++))
        echo -e "${GREEN}✓${NC} $message"
    else
        ((failed_count++))
        echo -e "${RED}✗${NC} $message"
    fi
}

assert_false() {
    local command="$1"
    local message="${2:-$1}"

    ((test_count++))

    if ! eval "$command"; then
        ((passed_count++))
        echo -e "${GREEN}✓${NC} $message"
    else
        ((failed_count++))
        echo -e "${RED}✗${NC} $message"
    fi
}

# Test example
test_string_functions() {
    # Setup
    source ../lib/string.sh

    # Test uppercase
    result=$(to_upper "hello")
    assert_equals "HELLO" "$result" "to_upper converts to uppercase"

    # Test lowercase
    result=$(to_lower "WORLD")
    assert_equals "world" "$result" "to_lower converts to lowercase"

    # Test trim
    result=$(trim "  spaces  ")
    assert_equals "spaces" "$result" "trim removes spaces"
}

# Integration test
test_script_integration() {
    # Create test environment
    local test_dir=$(mktemp -d)
    trap "rm -rf $test_dir" EXIT

    # Create test files
    echo "test data" > "$test_dir/input.txt"

    # Run script
    ../bin/myapp "$test_dir/input.txt" "$test_dir/output.txt"

    # Verify results
    assert_true "[[ -f '$test_dir/output.txt' ]]" "Output file created"

    local content=$(cat "$test_dir/output.txt")
    assert_equals "expected output" "$content" "Output content is correct"
}

# Run tests
run_tests() {
    echo "Running tests..."

    test_string_functions
    test_script_integration

    echo
    echo "Results: $passed_count passed, $failed_count failed out of $test_count tests"

    [[ $failed_count -eq 0 ]]
}

# Mocking external commands
mock_curl() {
    case "$*" in
        *success*)
            echo '{"status": "success"}'
            return 0
            ;;
        *)
            echo '{"status": "error"}'
            return 1
            ;;
    esac
}

# Override curl for testing
alias curl=mock_curl

# Test with mock
test_api_call() {
    result=$(make_api_call "success")
    assert_equals '{"status": "success"}' "$result" "API call succeeds"
}
```

## Documentation: Future You Will Thank You

### Self-Documenting Scripts

```bash
#!/usr/bin/env bash
# self_documenting.sh - Scripts that explain themselves

#######################################
# Description: Process data files and generate reports
# Author: Your Name
# Version: 1.0.0
# License: MIT
# Dependencies: jq, curl, awk
#######################################

# Generate help from comments
show_help() {
    cat << 'EOF'
NAME
    process_data - Process data files and generate reports

SYNOPSIS
    process_data [OPTIONS] INPUT_FILE OUTPUT_FILE

DESCRIPTION
    This script processes various data formats and generates
    comprehensive reports with multiple output options.

OPTIONS
    -h, --help          Show this help message
    -v, --verbose       Enable verbose output
    -d, --debug         Enable debug mode
    -f, --format TYPE   Output format (json|csv|html)
    -o, --output FILE   Output file (default: stdout)
    --dry-run          Show what would be done without doing it

EXAMPLES
    # Process JSON data to CSV
    process_data --format csv input.json output.csv

    # Debug mode with verbose output
    process_data -vd input.txt output.txt

    # Dry run to see what would happen
    process_data --dry-run data.json report.html

ENVIRONMENT
    DEBUG              Set to 1 to enable debug output
    VERBOSE           Set to 1 to enable verbose output
    CONFIG_FILE       Path to configuration file

FILES
    ~/.process_data/config    Default configuration file
    /tmp/process_data.log     Log file

EXIT STATUS
    0    Success
    1    General error
    2    Invalid arguments
    3    File not found
    4    Permission denied

BUGS
    Report bugs to: bugs@example.com

SEE ALSO
    jq(1), awk(1)
EOF
}

# Function documentation
#######################################
# Process a single file
# Globals:
#   DEBUG
#   VERBOSE
# Arguments:
#   $1 - Input file path
#   $2 - Output format (json|csv|html)
# Returns:
#   0 on success, 1 on error
# Outputs:
#   Processed data to stdout
#######################################
process_file() {
    local input_file="$1"
    local format="${2:-json}"

    [[ "$VERBOSE" == "1" ]] && echo "Processing $input_file as $format"

    # Processing logic...
}

# Inline documentation
: <<'DOCUMENTATION'
This section contains detailed implementation notes that don't
belong in user-facing documentation but are important for
maintainers.

Algorithm:
1. Parse input file to detect format
2. Validate data structure
3. Apply transformations
4. Generate output in requested format

Performance considerations:
- Use streaming for large files
- Cache compiled regex patterns
- Batch database operations

Known issues:
- Unicode handling in CSV export
- Memory usage with files > 1GB
DOCUMENTATION
```

## Modern Shell Patterns for 2025

### Async Patterns

```bash
#!/usr/bin/env bash
# async_patterns.sh - Parallel processing in shell

# Parallel execution with job control
parallel_process() {
    local -a pids=()
    local max_jobs="${MAX_JOBS:-4}"

    for file in *.txt; do
        # Wait if too many jobs
        while [[ $(jobs -r | wc -l) -ge $max_jobs ]]; do
            sleep 0.1
        done

        # Start background job
        process_file "$file" &
        pids+=($!)
    done

    # Wait for all jobs
    local failed=0
    for pid in "${pids[@]}"; do
        if ! wait "$pid"; then
            ((failed++))
        fi
    done

    [[ $failed -eq 0 ]]
}

# Producer-consumer pattern
producer_consumer() {
    local pipe=$(mktemp -u)
    mkfifo "$pipe"
    trap "rm -f $pipe" EXIT

    # Producer
    {
        for i in {1..100}; do
            echo "Task $i"
        done
    } > "$pipe" &

    # Consumers
    for worker in {1..4}; do
        {
            while read -r task; do
                echo "Worker $worker processing $task"
                sleep 0.1
            done
        } < "$pipe" &
    done

    wait
}

# Event-driven pattern
event_loop() {
    local event_dir=$(mktemp -d)
    trap "rm -rf $event_dir" EXIT

    # Event handler
    handle_event() {
        local event_file="$1"
        local event_type=$(basename "$event_file" .event)

        case "$event_type" in
            start)
                echo "Starting service"
                ;;
            stop)
                echo "Stopping service"
                ;;
            reload)
                echo "Reloading configuration"
                ;;
        esac

        rm "$event_file"
    }

    # Event loop
    while true; do
        for event in "$event_dir"/*.event; do
            [[ -f "$event" ]] && handle_event "$event"
        done
        sleep 0.1
    done &

    local loop_pid=$!

    # Emit events
    touch "$event_dir/start.event"
    sleep 1
    touch "$event_dir/reload.event"
    sleep 1
    touch "$event_dir/stop.event"
    sleep 1

    kill "$loop_pid"
}
```

### Configuration Management

```bash
#!/usr/bin/env bash
# config_management.sh - Modern configuration patterns

# Layered configuration
load_config() {
    # Default configuration
    declare -gA CONFIG=(
        [log_level]="INFO"
        [port]="8080"
        [database]="postgresql://localhost/myapp"
    )

    # System configuration
    [[ -f /etc/myapp/config ]] && source /etc/myapp/config

    # User configuration
    [[ -f ~/.myapp/config ]] && source ~/.myapp/config

    # Local configuration
    [[ -f ./.myapp.conf ]] && source ./.myapp.conf

    # Environment variables override all
    [[ -n "${LOG_LEVEL:-}" ]] && CONFIG[log_level]="$LOG_LEVEL"
    [[ -n "${PORT:-}" ]] && CONFIG[port]="$PORT"
    [[ -n "${DATABASE_URL:-}" ]] && CONFIG[database]="$DATABASE_URL"

    # Validate configuration
    validate_config
}

# JSON configuration
load_json_config() {
    local config_file="${1:-config.json}"

    while IFS="=" read -r key value; do
        CONFIG["$key"]="$value"
    done < <(jq -r 'to_entries[] | "\(.key)=\(.value)"' "$config_file")
}

# Type-safe configuration
get_config() {
    local key="$1"
    local type="${2:-string}"
    local default="${3:-}"

    local value="${CONFIG[$key]:-$default}"

    case "$type" in
        int)
            [[ "$value" =~ ^-?[0-9]+$ ]] || die "Config $key must be integer"
            ;;
        bool)
            [[ "$value" =~ ^(true|false|0|1)$ ]] || die "Config $key must be boolean"
            ;;
        port)
            [[ "$value" =~ ^[0-9]+$ ]] || die "Config $key must be port number"
            (( value >= 1 && value <= 65535 )) || die "Invalid port: $value"
            ;;
        url)
            [[ "$value" =~ ^https?:// ]] || die "Config $key must be URL"
            ;;
    esac

    echo "$value"
}

# Usage
port=$(get_config "port" "port" "8080")
debug=$(get_config "debug" "bool" "false")
```

Best practices evolve, but the fundamentals remain: be paranoid, be explicit, be kind to future maintainers (especially when that's you at 3 AM). Follow these guidelines, and your shell scripts will be maintainable, reliable, and won't accidentally delete production databases. Probably.

---

*Next Chapter: Performance and Optimization (Making Shell Scripts Fast Enough to Compete with Real Programming Languages)*