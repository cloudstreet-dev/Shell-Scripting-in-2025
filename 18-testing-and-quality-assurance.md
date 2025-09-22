# Chapter 18: Testing and Quality Assurance - Because "It Works on My Machine" Isn't Good Enough

*"Testing is doubting." - Anonymous developer who learned the hard way*

Welcome to the chapter where we turn your "YOLO deployment" scripts into bulletproof code that even your future self will thank you for writing. Yes, you can (and should) test shell scripts!

## Why Test Shell Scripts?

Shell scripts have a reputation for being "write once, pray always" code. But in 2025, we have tools and techniques that make shell script testing as rigorous as any other language. Here's why you should care:

1. **Shell scripts often have root access** - One typo can rm -rf your entire infrastructure
2. **They're critical path** - Boot scripts, deployment automation, data pipelines
3. **They handle production data** - Bugs mean data loss, corruption, or breaches
4. **They're hard to debug in production** - Better to catch issues before 3 AM pages

```bash
#!/bin/bash
# The difference between tested and untested code

# Untested (prayer-based development)
rm -rf $TEMP_DIR/*  # What if TEMP_DIR is unset?

# Tested (confidence-based development)
cleanup_temp() {
    local dir="${1:?Error: cleanup_temp requires directory argument}"
    [[ -d "$dir" ]] || return 1
    [[ "$dir" != "/" ]] || return 1
    [[ "$dir" != "$HOME" ]] || return 1
    rm -rf "${dir:?}"/*
}
# This function has unit tests!
```

## Testing Frameworks

### BATS: Bash Automated Testing System

BATS is the pytest of shell scripting - simple, powerful, and actually enjoyable to use.

#### Installation

```bash
# npm (easiest)
npm install -g bats

# Homebrew (macOS)
brew install bats-core

# Git (manual)
git clone https://github.com/bats-core/bats-core.git
cd bats-core
./install.sh /usr/local
```

#### Your First BATS Test

```bash
#!/usr/bin/env bats
# test_hello.bats

# Setup and teardown
setup() {
    # Run before each test
    export TEST_DIR="$(mktemp -d)"
    source ./my_script.sh
}

teardown() {
    # Run after each test
    rm -rf "$TEST_DIR"
}

# Basic test
@test "addition using bc" {
    result="$(echo 2+2 | bc)"
    [ "$result" -eq 4 ]
}

# Testing function output
@test "hello function returns greeting" {
    run hello_world "Alice"
    [ "$status" -eq 0 ]
    [ "$output" = "Hello, Alice!" ]
}

# Testing failure conditions
@test "fails with missing argument" {
    run hello_world
    [ "$status" -eq 1 ]
    [[ "$output" =~ "Error" ]]
}

# Testing file operations
@test "creates config file" {
    run create_config "$TEST_DIR/config.conf"
    [ "$status" -eq 0 ]
    [ -f "$TEST_DIR/config.conf" ]
    grep -q "VERSION=1.0" "$TEST_DIR/config.conf"
}

# Skip tests conditionally
@test "docker-dependent test" {
    command -v docker || skip "Docker not installed"
    run docker_wrapper "alpine" "echo hello"
    [ "$status" -eq 0 ]
}
```

#### Advanced BATS Features

```bash
#!/usr/bin/env bats
# advanced_tests.bats

load 'test_helper/bats-support/load'
load 'test_helper/bats-assert/load'

# Using helper libraries
@test "complex assertions with bats-assert" {
    run some_complex_function
    assert_success
    assert_output --partial "Expected string"
    assert_line --index 0 "First line"
    refute_output --partial "Should not appear"
}

# Testing with fixtures
@test "processes sample data correctly" {
    # Copy fixture data
    cp "$BATS_TEST_DIRNAME/fixtures/sample.csv" "$TEST_DIR/"

    run process_csv "$TEST_DIR/sample.csv"
    assert_success

    # Check output
    [ -f "$TEST_DIR/sample_processed.csv" ]
    line_count=$(wc -l < "$TEST_DIR/sample_processed.csv")
    [ "$line_count" -eq 100 ]
}

# Parameterized tests
@test "validates various email formats" {
    local -a valid_emails=(
        "user@example.com"
        "user+tag@example.co.uk"
        "user.name@example-domain.org"
    )

    for email in "${valid_emails[@]}"; do
        run validate_email "$email"
        assert_success "Failed for: $email"
    done

    local -a invalid_emails=(
        "not-an-email"
        "@example.com"
        "user@"
        "user @example.com"
    )

    for email in "${invalid_emails[@]}"; do
        run validate_email "$email"
        assert_failure "Should have failed for: $email"
    done
}

# Testing background processes
@test "daemon starts and stops correctly" {
    run start_daemon
    assert_success

    # Check PID file
    [ -f "$TEST_DIR/daemon.pid" ]
    pid=$(cat "$TEST_DIR/daemon.pid")

    # Verify process is running
    kill -0 "$pid" 2>/dev/null

    # Stop daemon
    run stop_daemon
    assert_success

    # Verify process stopped
    ! kill -0 "$pid" 2>/dev/null
}
```

### ShellSpec: BDD-Style Testing

ShellSpec brings behavior-driven development to shell scripts.

```bash
# Install ShellSpec
curl -fsSL https://git.io/shellspec | sh

# spec/my_script_spec.sh
Describe 'my_script.sh'
    Include ./my_script.sh

    Describe 'calculate()'
        It 'adds two numbers'
            When call calculate 2 + 3
            The output should equal 5
        End

        It 'multiplies two numbers'
            When call calculate 4 '*' 5
            The output should equal 20
        End

        It 'handles division by zero'
            When call calculate 10 / 0
            The status should be failure
            The stderr should include "Division by zero"
        End
    End

    Describe 'file operations'
        setup() {
            TEST_FILE=$(mktemp)
        }

        cleanup() {
            rm -f "$TEST_FILE"
        }

        BeforeEach 'setup'
        AfterEach 'cleanup'

        It 'writes to file'
            When call write_config "$TEST_FILE"
            The file "$TEST_FILE" should be exist
            The file "$TEST_FILE" should be file
            The file "$TEST_FILE" should be readable
        End
    End
End
```

## Unit Testing Patterns

### Testing Functions in Isolation

```bash
#!/bin/bash
# math_lib.sh - Library to test

add() {
    echo $(( $1 + $2 ))
}

multiply() {
    echo $(( $1 * $2 ))
}

divide() {
    if [ "$2" -eq 0 ]; then
        echo "Error: Division by zero" >&2
        return 1
    fi
    echo $(( $1 / $2 ))
}

# Complex function with dependencies
process_data() {
    local input_file="$1"
    local output_file="$2"

    # Validate inputs
    [[ -f "$input_file" ]] || return 1
    [[ -n "$output_file" ]] || return 1

    # Process
    while IFS= read -r line; do
        echo "$(process_line "$line")"
    done < "$input_file" > "$output_file"
}

process_line() {
    echo "$1" | tr '[:lower:]' '[:upper:]'
}
```

```bash
#!/usr/bin/env bats
# test_math_lib.bats

setup() {
    source ./math_lib.sh
}

# Unit tests for pure functions
@test "add function" {
    result=$(add 5 3)
    [ "$result" -eq 8 ]
}

@test "multiply function" {
    result=$(multiply 4 6)
    [ "$result" -eq 24 ]
}

@test "divide function succeeds" {
    result=$(divide 10 2)
    [ "$result" -eq 5 ]
}

@test "divide by zero returns error" {
    run divide 10 0
    [ "$status" -eq 1 ]
    [[ "$output" =~ "Division by zero" ]]
}

# Mocking external dependencies
@test "process_data with mocked process_line" {
    # Override the function
    process_line() {
        echo "MOCKED: $1"
    }

    # Create test data
    echo -e "line1\nline2" > "$BATS_TMPDIR/input.txt"

    # Run function
    run process_data "$BATS_TMPDIR/input.txt" "$BATS_TMPDIR/output.txt"
    [ "$status" -eq 0 ]

    # Verify output
    [ -f "$BATS_TMPDIR/output.txt" ]
    grep -q "MOCKED: line1" "$BATS_TMPDIR/output.txt"
    grep -q "MOCKED: line2" "$BATS_TMPDIR/output.txt"
}
```

### Testing Command-Line Scripts

```bash
#!/bin/bash
# mytool.sh - CLI tool to test

set -euo pipefail

usage() {
    cat <<EOF
Usage: $(basename "$0") [OPTIONS] FILE

Options:
    -h, --help      Show this help
    -v, --verbose   Verbose output
    -o, --output    Output file (default: stdout)
EOF
}

main() {
    local verbose=false
    local output_file=""
    local input_file=""

    # Parse arguments
    while [[ $# -gt 0 ]]; do
        case $1 in
            -h|--help)
                usage
                exit 0
                ;;
            -v|--verbose)
                verbose=true
                shift
                ;;
            -o|--output)
                output_file="$2"
                shift 2
                ;;
            -*)
                echo "Unknown option: $1" >&2
                usage >&2
                exit 1
                ;;
            *)
                input_file="$1"
                shift
                ;;
        esac
    done

    # Validate input
    if [[ -z "$input_file" ]]; then
        echo "Error: Input file required" >&2
        usage >&2
        exit 1
    fi

    if [[ ! -f "$input_file" ]]; then
        echo "Error: File not found: $input_file" >&2
        exit 1
    fi

    # Process file
    if [[ "$verbose" == true ]]; then
        echo "Processing: $input_file" >&2
    fi

    # Do the work
    local result
    result=$(cat "$input_file" | wc -l)

    # Output results
    if [[ -n "$output_file" ]]; then
        echo "$result" > "$output_file"
    else
        echo "$result"
    fi
}

# Only run main if script is executed directly
if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    main "$@"
fi
```

```bash
#!/usr/bin/env bats
# test_mytool.bats

# Test the CLI interface
@test "shows help with -h" {
    run ./mytool.sh -h
    [ "$status" -eq 0 ]
    [[ "$output" =~ "Usage:" ]]
}

@test "requires input file" {
    run ./mytool.sh
    [ "$status" -eq 1 ]
    [[ "$output" =~ "Input file required" ]]
}

@test "fails with non-existent file" {
    run ./mytool.sh /nonexistent/file.txt
    [ "$status" -eq 1 ]
    [[ "$output" =~ "File not found" ]]
}

@test "processes file correctly" {
    echo -e "line1\nline2\nline3" > "$BATS_TMPDIR/test.txt"
    run ./mytool.sh "$BATS_TMPDIR/test.txt"
    [ "$status" -eq 0 ]
    [ "$output" = "3" ]
}

@test "writes to output file with -o" {
    echo -e "a\nb\nc\nd" > "$BATS_TMPDIR/input.txt"
    run ./mytool.sh -o "$BATS_TMPDIR/output.txt" "$BATS_TMPDIR/input.txt"
    [ "$status" -eq 0 ]
    [ -f "$BATS_TMPDIR/output.txt" ]
    [ "$(cat "$BATS_TMPDIR/output.txt")" = "4" ]
}

@test "verbose mode prints to stderr" {
    echo "test" > "$BATS_TMPDIR/test.txt"
    run ./mytool.sh -v "$BATS_TMPDIR/test.txt"
    [ "$status" -eq 0 ]
    [[ "$stderr" =~ "Processing:" ]]
}
```

## Integration Testing

### Testing Script Interactions

```bash
#!/usr/bin/env bats
# integration_tests.bats

# Test multiple scripts working together
@test "pipeline integration test" {
    # Setup test data
    cat > "$BATS_TMPDIR/data.csv" <<EOF
id,name,value
1,alice,100
2,bob,200
3,charlie,300
EOF

    # Run pipeline
    ./extract.sh "$BATS_TMPDIR/data.csv" | \
    ./transform.sh | \
    ./load.sh "$BATS_TMPDIR/output.db"

    # Verify results
    [ -f "$BATS_TMPDIR/output.db" ]
    result=$(sqlite3 "$BATS_TMPDIR/output.db" "SELECT COUNT(*) FROM data")
    [ "$result" -eq 3 ]
}

# Test with external services
@test "API integration test" {
    # Start mock server
    python3 -m http.server 8080 &
    server_pid=$!
    sleep 2

    # Run script that calls API
    run ./api_client.sh http://localhost:8080/api
    [ "$status" -eq 0 ]

    # Cleanup
    kill $server_pid
}

# Test with Docker containers
@test "database integration test" {
    # Start PostgreSQL container
    docker run -d --name test-postgres \
        -e POSTGRES_PASSWORD=test \
        -p 5432:5432 \
        postgres:13

    # Wait for database
    sleep 5

    # Run migration script
    run ./migrate.sh localhost 5432 test
    [ "$status" -eq 0 ]

    # Verify tables created
    tables=$(docker exec test-postgres psql -U postgres -c "\dt" | grep -c table)
    [ "$tables" -gt 0 ]

    # Cleanup
    docker stop test-postgres
    docker rm test-postgres
}
```

## Code Coverage

### Using kcov for Shell Script Coverage

```bash
# Install kcov
apt-get install kcov  # Debian/Ubuntu
brew install kcov     # macOS

# Run tests with coverage
kcov coverage bats test_*.bats

# Generate coverage report
kcov --exclude-path=/usr coverage bats test_*.bats

# View results
open coverage/index.html
```

### bashcov - Ruby-based Coverage Tool

```bash
# Install bashcov
gem install bashcov

# Run with coverage
bashcov bats test_*.bats

# Results in coverage/ directory
```

### DIY Coverage Tracking

```bash
#!/bin/bash
# coverage_wrapper.sh - Simple coverage tracking

# Enable debugging and trace
set -x
PS4='COVERAGE:${BASH_SOURCE}:${LINENO}: '

# Redirect trace output
exec 2> >(tee coverage.trace)

# Source the script to test
source ./script_to_test.sh

# Run tests
"$@"

# Parse coverage
awk '/^COVERAGE:/ {print $2}' coverage.trace | \
    sort -u | \
    while read -r line; do
        echo "Executed: $line"
    done
```

## Static Analysis

### ShellCheck Integration

```bash
#!/bin/bash
# quality_check.sh - Comprehensive quality checks

run_shellcheck() {
    local errors=0

    echo "Running ShellCheck..."
    while IFS= read -r -d '' file; do
        if ! shellcheck -S error "$file"; then
            ((errors++))
        fi
    done < <(find . -name "*.sh" -type f -print0)

    return $errors
}

run_shfmt() {
    echo "Checking formatting..."
    if ! shfmt -d -i 4 .; then
        echo "Format errors found. Run: shfmt -w -i 4 ."
        return 1
    fi
}

check_complexity() {
    echo "Checking cyclomatic complexity..."
    for file in *.sh; do
        complexity=$(grep -c -E '(if |while |for |case )' "$file")
        if [ "$complexity" -gt 10 ]; then
            echo "Warning: $file has high complexity: $complexity"
        fi
    done
}

main() {
    local failed=0

    run_shellcheck || ((failed++))
    run_shfmt || ((failed++))
    check_complexity

    if [ "$failed" -eq 0 ]; then
        echo "✅ All quality checks passed!"
    else
        echo "❌ Quality checks failed: $failed issues"
        exit 1
    fi
}

main "$@"
```

## Continuous Integration

### GitHub Actions

```yaml
# .github/workflows/test.yml
name: Test Shell Scripts

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        shell: [bash, sh, zsh]

    steps:
    - uses: actions/checkout@v3

    - name: Install dependencies
      run: |
        npm install -g bats
        sudo apt-get install -y shellcheck shfmt

    - name: Lint scripts
      run: |
        find . -name "*.sh" -type f -exec shellcheck {} +

    - name: Check formatting
      run: |
        shfmt -d -i 4 .

    - name: Run unit tests
      run: |
        bats test/*.bats

    - name: Run integration tests
      run: |
        bats integration/*.bats

    - name: Generate coverage report
      run: |
        sudo apt-get install -y kcov
        kcov coverage bats test/*.bats

    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        directory: ./coverage
```

### GitLab CI

```yaml
# .gitlab-ci.yml
stages:
  - lint
  - test
  - coverage

variables:
  DEBIAN_FRONTEND: noninteractive

before_script:
  - apt-get update -qq
  - apt-get install -y -qq shellcheck bats

lint:
  stage: lint
  script:
    - find . -name "*.sh" -type f -exec shellcheck {} +

unit-tests:
  stage: test
  script:
    - bats test/*.bats
  artifacts:
    reports:
      junit: test-results.xml

integration-tests:
  stage: test
  services:
    - docker:dind
  script:
    - bats integration/*.bats

coverage:
  stage: coverage
  script:
    - apt-get install -y kcov
    - kcov coverage bats test/*.bats
  artifacts:
    paths:
      - coverage/
  coverage: '/Coverage: \d+\.\d+%/'
```

## Test-Driven Development (TDD) for Shell Scripts

### The TDD Workflow

```bash
#!/usr/bin/env bats
# tdd_example.bats - Write tests first!

# Step 1: Write a failing test
@test "parse_json extracts field value" {
    json='{"name": "Alice", "age": 30}'
    run parse_json "$json" "name"
    [ "$status" -eq 0 ]
    [ "$output" = "Alice" ]
}

# Step 2: Implement minimal code to pass
# parse_json() {
#     echo "$1" | jq -r ".$2"
# }

# Step 3: Refactor
# parse_json() {
#     local json="$1"
#     local field="$2"
#
#     if ! command -v jq &>/dev/null; then
#         echo "Error: jq not installed" >&2
#         return 1
#     fi
#
#     echo "$json" | jq -r ".$field" 2>/dev/null || {
#         echo "Error: Failed to parse JSON" >&2
#         return 1
#     }
# }

# Step 4: Add more tests
@test "parse_json handles invalid JSON" {
    run parse_json "not json" "field"
    [ "$status" -eq 1 ]
    [[ "$output" =~ "Error" ]]
}

@test "parse_json handles missing field" {
    json='{"name": "Bob"}'
    run parse_json "$json" "age"
    [ "$status" -eq 0 ]
    [ "$output" = "null" ]
}

@test "parse_json handles nested fields" {
    json='{"user": {"name": "Charlie", "email": "charlie@example.com"}}'
    run parse_json "$json" "user.name"
    [ "$status" -eq 0 ]
    [ "$output" = "Charlie" ]
}
```

## Performance Testing

### Benchmarking Scripts

```bash
#!/bin/bash
# benchmark.sh - Performance testing framework

benchmark() {
    local name="$1"
    local command="$2"
    local iterations="${3:-100}"

    echo "Benchmarking: $name"
    echo "Iterations: $iterations"

    # Warm up
    eval "$command" &>/dev/null

    # Measure
    local start_time
    start_time=$(date +%s.%N)

    for ((i=1; i<=iterations; i++)); do
        eval "$command" &>/dev/null
    done

    local end_time
    end_time=$(date +%s.%N)

    # Calculate results
    local total_time
    total_time=$(echo "$end_time - $start_time" | bc)
    local avg_time
    avg_time=$(echo "scale=6; $total_time / $iterations" | bc)

    echo "Total time: ${total_time}s"
    echo "Average time: ${avg_time}s"
    echo "Operations/sec: $(echo "scale=2; $iterations / $total_time" | bc)"
    echo
}

# Compare implementations
compare_implementations() {
    # Test data
    seq 1 10000 > /tmp/test_data.txt

    benchmark "grep approach" "grep '^1' /tmp/test_data.txt"
    benchmark "awk approach" "awk '/^1/' /tmp/test_data.txt"
    benchmark "sed approach" "sed -n '/^1/p' /tmp/test_data.txt"
    benchmark "pure bash" "while read line; do [[ \$line =~ ^1 ]] && echo \$line; done < /tmp/test_data.txt"

    rm /tmp/test_data.txt
}

# Memory profiling
profile_memory() {
    local script="$1"

    echo "Memory profiling: $script"

    # Use /usr/bin/time for memory stats
    /usr/bin/time -v "$script" 2>&1 | grep -E "(Maximum resident|Peak)"
}

# Load testing
load_test() {
    local script="$1"
    local concurrent="${2:-10}"
    local requests="${3:-100}"

    echo "Load testing: $script"
    echo "Concurrent: $concurrent, Requests: $requests"

    local pids=()
    local start_time
    start_time=$(date +%s)

    # Launch concurrent processes
    for ((i=1; i<=concurrent; i++)); do
        (
            for ((j=1; j<=requests/concurrent; j++)); do
                "$script" &>/dev/null
            done
        ) &
        pids+=($!)
    done

    # Wait for all to complete
    for pid in "${pids[@]}"; do
        wait "$pid"
    done

    local end_time
    end_time=$(date +%s)
    local duration=$((end_time - start_time))

    echo "Duration: ${duration}s"
    echo "Requests/sec: $(echo "scale=2; $requests / $duration" | bc)"
}
```

## Mutation Testing

```bash
#!/bin/bash
# mutation_test.sh - Test your tests!

mutate_script() {
    local script="$1"
    local output="$2"

    # Create mutations
    cp "$script" "$output"

    # Mutation 1: Change comparison operators
    sed -i 's/-eq/-ne/g' "$output"

    # Run tests against mutated script
    if bats test_*.bats 2>/dev/null; then
        echo "❌ Mutation survived: comparison operator change"
        return 1
    fi

    # Mutation 2: Remove error checking
    cp "$script" "$output"
    sed -i 's/\[\[ -f/\[\[ ! -f/g' "$output"

    if bats test_*.bats 2>/dev/null; then
        echo "❌ Mutation survived: file check inversion"
        return 1
    fi

    echo "✅ All mutations killed - good test coverage!"
}
```

## Property-Based Testing

```bash
#!/usr/bin/env bats
# property_tests.bats - Test properties, not examples

# Generate random test data
generate_string() {
    local length="${1:-10}"
    tr -dc 'a-zA-Z0-9' < /dev/urandom | fold -w "$length" | head -n 1
}

generate_number() {
    local min="${1:-1}"
    local max="${2:-100}"
    echo $((RANDOM % (max - min + 1) + min))
}

# Property: reversing twice returns original
@test "reverse function is idempotent" {
    for _ in {1..100}; do
        original=$(generate_string 20)
        reversed=$(echo "$original" | rev)
        double_reversed=$(echo "$reversed" | rev)
        [ "$original" = "$double_reversed" ]
    done
}

# Property: sorted output is always ascending
@test "sort function maintains order" {
    for _ in {1..100}; do
        # Generate random numbers
        numbers=""
        for _ in {1..10}; do
            numbers+="$(generate_number 1 1000)\n"
        done

        # Sort and verify order
        sorted=$(echo -e "$numbers" | sort -n)
        prev=0
        while read -r num; do
            [ "$num" -ge "$prev" ]
            prev=$num
        done <<< "$sorted"
    done
}

# Property: compression reduces size (usually)
@test "compression reduces file size" {
    for _ in {1..50}; do
        # Generate random file
        size=$(generate_number 1000 10000)
        dd if=/dev/urandom of=/tmp/test_file bs=1 count="$size" 2>/dev/null

        # Compress
        gzip -c /tmp/test_file > /tmp/test_file.gz

        # Check size (allowing for small files that might grow)
        original_size=$(stat -c%s /tmp/test_file)
        compressed_size=$(stat -c%s /tmp/test_file.gz)

        if [ "$original_size" -gt 100 ]; then
            [ "$compressed_size" -lt "$original_size" ]
        fi

        rm /tmp/test_file /tmp/test_file.gz
    done
}
```

## Testing Best Practices

### The Testing Pyramid

```bash
#!/bin/bash
# test_strategy.sh - Balanced testing approach

# Level 1: Unit Tests (70% of tests)
# Fast, focused, numerous
run_unit_tests() {
    echo "Running unit tests..."
    bats test/unit/*.bats
}

# Level 2: Integration Tests (20% of tests)
# Test component interactions
run_integration_tests() {
    echo "Running integration tests..."
    bats test/integration/*.bats
}

# Level 3: End-to-End Tests (10% of tests)
# Full system tests
run_e2e_tests() {
    echo "Running E2E tests..."
    bats test/e2e/*.bats
}

# Test organization
create_test_structure() {
    mkdir -p test/{unit,integration,e2e,fixtures,helpers}

    cat > test/helpers/common.bash <<'EOF'
# Common test helpers
create_temp_dir() {
    mktemp -d "${TMPDIR:-/tmp}/test.XXXXXX"
}

cleanup_temp_dir() {
    rm -rf "$1"
}

assert_file_contains() {
    local file="$1"
    local content="$2"
    grep -q "$content" "$file"
}
EOF
}
```

### Test Naming Conventions

```bash
#!/usr/bin/env bats
# Good test names are descriptive

# ❌ Bad: Unclear what's being tested
@test "test1" {
    run my_function
    [ "$status" -eq 0 ]
}

# ✅ Good: Clear description of behavior
@test "validate_email returns success for valid email format" {
    run validate_email "user@example.com"
    [ "$status" -eq 0 ]
}

# ✅ Good: Describes the failure condition
@test "validate_email returns error for email without @ symbol" {
    run validate_email "userexample.com"
    [ "$status" -eq 1 ]
    [[ "$output" =~ "Invalid email format" ]]
}

# ✅ Good: Includes context
@test "database backup creates timestamped archive when run with --full flag" {
    run backup_database --full
    [ "$status" -eq 0 ]
    [ -f "./backups/db_$(date +%Y%m%d).tar.gz" ]
}
```

## Debugging Tests

```bash
#!/usr/bin/env bats
# debug_helpers.bats

# Debug helper functions
debug() {
    echo "# DEBUG: $*" >&3
}

@test "complex test with debugging" {
    debug "Starting test"

    local input="test data"
    debug "Input: $input"

    run process_data "$input"
    debug "Status: $status"
    debug "Output: $output"

    [ "$status" -eq 0 ]
}

# Run with debugging:
# bats --tap test.bats 3>&1
```

## Conclusion: Test All The Things!

You've now got a complete testing arsenal for your shell scripts. No more "it worked when I tested it manually" excuses. With these tools and techniques:

1. **Write tests first** - TDD isn't just for "real" languages
2. **Test at multiple levels** - Unit, integration, and E2E
3. **Automate everything** - CI/CD pipeline or it didn't happen
4. **Measure coverage** - If it's not tested, it's broken
5. **Keep tests maintainable** - Clear names, good organization

Your shell scripts are now:
- ✅ Tested like production code
- ✅ Refactorable with confidence
- ✅ Documented through tests
- ✅ Professional AF

Remember: A shell script without tests is just a future 3 AM production incident waiting to happen. Test your scripts like your sleep depends on it - because it does!

*Next up: Chapter 19 - CLI Coding Tools, where we'll explore how AI assistants are revolutionizing shell scripting!*