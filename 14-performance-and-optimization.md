# Chapter 14: Performance and Optimization

> "My shell script processes 10GB in 3 hours." "Why not use Python?" "Because then it would take 4 hours to figure out the dependencies." - Production Debugging Session, 2025

Shell scripts have a reputation for being slow. This reputation is deserved. But with the right techniques, you can make them slow efficiently, which is almost like being fast. This chapter covers how to make shell scripts perform well enough that nobody suggests rewriting them in a "real" language.

## Understanding Shell Performance

### Where Shell Scripts Spend Time

```bash
#!/usr/bin/env bash
# performance_profiling.sh - Finding the bottlenecks

# Simple profiler using PS4
profiling_demo() {
    # Enable profiling
    PS4='+ $(date "+%s.%N") ${BASH_SOURCE}:${LINENO}: ${FUNCNAME[0]:+${FUNCNAME[0]}(): }'
    set -x

    # Your code here
    sleep 0.1
    echo "Processing..." > /dev/null
    for i in {1..100}; do
        echo "$i" > /dev/null
    done

    set +x
}

# Better profiling with timing
time_command() {
    local start=$(date +%s%N)
    "$@"
    local end=$(date +%s%N)
    local duration=$(( (end - start) / 1000000 ))
    echo "Command '$*' took ${duration}ms" >&2
}

# Profiling with flamegraph
profile_with_flamegraph() {
    # Requires flamegraph tools
    bash -x script.sh 2>&1 | \
        awk '/^+/ {print $2, $NF}' | \
        flamegraph.pl > profile.svg
}

# Detailed timing analysis
analyze_script_performance() {
    local script="$1"

    # Count external commands
    echo "External command calls:"
    grep -E '(^|[^a-zA-Z])(ls|cat|grep|awk|sed|sort|uniq|wc|find)' "$script" | \
        awk '{print $1}' | sort | uniq -c | sort -rn

    # Count subshells
    echo -e "\nSubshell creations:"
    grep -c '$(' "$script" || echo "0"

    # Count pipes
    echo -e "\nPipe operations:"
    grep -c '|' "$script" || echo "0"

    # Find loops with external commands
    echo -e "\nLoops with external commands (performance killers):"
    awk '/for|while/ {loop=1} loop && /cat|grep|sed|awk/ {print NR": "$0} /done/ {loop=0}' "$script"
}

# The real culprits
performance_killers() {
    # SLOW: Command substitution in loop
    for file in *.txt; do
        size=$(wc -c < "$file")  # Fork for every file!
        echo "$file: $size"
    done

    # FAST: Batch processing
    wc -c *.txt

    # SLOW: Repeated external commands
    while read line; do
        echo "$line" | grep "pattern" | sed 's/old/new/'
    done < input.txt

    # FAST: Single pipeline
    sed 's/old/new/' input.txt | grep "pattern"

    # SLOW: Cat abuse (UUOC - Useless Use of Cat)
    cat file | grep "pattern"

    # FAST: Direct input
    grep "pattern" file

    # SLOW: Multiple sed/awk calls
    echo "$text" | sed 's/a/b/' | sed 's/c/d/' | sed 's/e/f/'

    # FAST: Single sed with multiple expressions
    echo "$text" | sed -e 's/a/b/' -e 's/c/d/' -e 's/e/f/'
}
```

## Optimization Techniques

### Avoiding Subshells and Forks

```bash
#!/usr/bin/env bash
# avoid_subshells.sh - Keeping it in the family

# SLOW: Subshell for each iteration
slow_read() {
    cat file.txt | while read line; do
        count=$((count + 1))  # Lost after loop!
    done
    echo "Count: $count"  # Still 0
}

# FAST: No subshell
fast_read() {
    while read line; do
        count=$((count + 1))
    done < file.txt
    echo "Count: $count"  # Correct count
}

# SLOW: Command substitution
slow_string_ops() {
    result=$(echo "$string" | tr 'a-z' 'A-Z')
    length=$(echo "$string" | wc -c)
}

# FAST: Parameter expansion
fast_string_ops() {
    result="${string^^}"  # Bash 4+ uppercase
    length="${#string}"
}

# SLOW: External commands for math
slow_math() {
    result=$(echo "scale=2; $a + $b" | bc)
    result=$(expr $a + $b)
}

# FAST: Arithmetic expansion
fast_math() {
    result=$((a + b))

    # For floating point, use built-in if available
    if command -v zsh >/dev/null; then
        result=$((a + b * 1.0))  # Zsh has floating point
    else
        # Or use awk once for multiple calculations
        result=$(awk -v a="$a" -v b="$b" 'BEGIN {print a + b}')
    fi
}

# SLOW: Multiple test commands
slow_conditions() {
    if [ -f "$file" ]; then
        if [ -r "$file" ]; then
            if [ -s "$file" ]; then
                process_file "$file"
            fi
        fi
    fi
}

# FAST: Single test with multiple conditions
fast_conditions() {
    if [[ -f "$file" && -r "$file" && -s "$file" ]]; then
        process_file "$file"
    fi
}

# SLOW: Grep in loop
slow_search() {
    for pattern in "${patterns[@]}"; do
        grep "$pattern" huge_file.txt
    done
}

# FAST: Single grep with patterns
fast_search() {
    printf '%s\n' "${patterns[@]}" | grep -f - huge_file.txt
}
```

### Built-in vs External Commands

```bash
#!/usr/bin/env bash
# builtin_vs_external.sh - Use what the shell gives you

# String operations: built-in vs external
benchmark_string_ops() {
    local string="Hello World from Bash"
    local iterations=1000

    # SLOW: External commands
    time for ((i=0; i<iterations; i++)); do
        upper=$(echo "$string" | tr '[:lower:]' '[:upper:]')
    done

    # FAST: Built-in parameter expansion
    time for ((i=0; i<iterations; i++)); do
        upper="${string^^}"
    done

    # SLOW: sed for substitution
    time for ((i=0; i<iterations; i++)); do
        result=$(echo "$string" | sed 's/World/Universe/')
    done

    # FAST: Parameter expansion
    time for ((i=0; i<iterations; i++)); do
        result="${string/World/Universe}"
    done
}

# File operations: smart batching
process_files_slow() {
    for file in *.log; do
        grep "ERROR" "$file" > "${file%.log}.errors"
        grep "WARNING" "$file" > "${file%.log}.warnings"
        wc -l "$file" > "${file%.log}.count"
    done
}

process_files_fast() {
    # Single pass with awk
    for file in *.log; do
        awk '
            /ERROR/ {errors++; print > FILENAME".errors"}
            /WARNING/ {warnings++; print > FILENAME".warnings"}
            END {
                print NR > FILENAME".count"
                print "Errors:", errors, "Warnings:", warnings
            }
        ' "$file"
    done
}

# Array operations: native vs external
array_operations() {
    local -a data=($(seq 1 10000))

    # SLOW: External sort
    sorted=($(printf '%s\n' "${data[@]}" | sort -n))

    # FAST: Bash built-in (if data fits pattern)
    # For numeric sort in bash, use associative array trick
    local -A temp
    for val in "${data[@]}"; do
        temp[$val]=1
    done
    sorted=("${!temp[@]}")

    # FASTEST: Don't sort if you don't need to
    # Keep data sorted as you build it
}
```

### Parallel Processing

```bash
#!/usr/bin/env bash
# parallel_processing.sh - Multi-core shell scripts

# Basic parallelization with &
parallel_basic() {
    for file in *.txt; do
        process_file "$file" &

        # Limit concurrent jobs
        while (( $(jobs -r | wc -l) >= 4 )); do
            sleep 0.1
        done
    done
    wait  # Wait for all background jobs
}

# GNU Parallel for serious work
parallel_gnu() {
    # Process files in parallel
    find . -name "*.log" | parallel -j 4 'grep ERROR {} > {.}.errors'

    # Parallel with progress
    parallel --progress -j 8 process_file {} ::: *.txt

    # Parallel with load balancing
    parallel --load 80% --noswap process_heavy_file {} ::: *.dat

    # Remote parallel execution
    parallel -S server1,server2,server3 --workdir . \
        ./process.sh {} ::: *.data
}

# xargs parallel mode
parallel_xargs() {
    # Basic parallel with xargs
    find . -name "*.jpg" | xargs -P 4 -I {} convert {} -resize 50% small_{}

    # With maximum args
    echo *.txt | xargs -n 1 -P 4 process_file
}

# Custom job pool implementation
job_pool() {
    local max_jobs="${1:-4}"
    local job_queue=()
    shift

    job_pool_worker() {
        while true; do
            # Get next job from queue
            if (( ${#job_queue[@]} > 0 )); then
                local job="${job_queue[0]}"
                job_queue=("${job_queue[@]:1}")
                eval "$job"
            else
                break
            fi
        done
    }

    # Fill job queue
    job_queue=("$@")

    # Start workers
    for ((i=0; i<max_jobs; i++)); do
        job_pool_worker &
    done

    wait
}

# Split and merge pattern
split_merge_parallel() {
    local input_file="$1"
    local num_chunks="${2:-4}"

    # Split file
    split -n "$num_chunks" "$input_file" chunk_

    # Process chunks in parallel
    for chunk in chunk_*; do
        process_chunk "$chunk" > "${chunk}.out" &
    done
    wait

    # Merge results
    cat chunk_*.out > result.txt
    rm chunk_*
}

# Producer-consumer with named pipes
producer_consumer() {
    local pipe="/tmp/work_queue_$$"
    mkfifo "$pipe"
    trap "rm -f $pipe" EXIT

    # Producer
    {
        for work in $(generate_work); do
            echo "$work"
        done
    } > "$pipe" &

    # Multiple consumers
    for i in {1..4}; do
        {
            while read work; do
                process_work "$work"
            done
        } < "$pipe" &
    done

    wait
}
```

## Memory Management

### Efficient Memory Usage

```bash
#!/usr/bin/env bash
# memory_management.sh - Don't eat all the RAM

# Stream processing instead of loading everything
process_large_file_bad() {
    # BAD: Loads entire file into memory
    local content=$(cat huge_file.txt)
    echo "$content" | while read line; do
        process_line "$line"
    done
}

process_large_file_good() {
    # GOOD: Stream processing
    while IFS= read -r line; do
        process_line "$line"
    done < huge_file.txt
}

# Chunked processing for huge datasets
process_in_chunks() {
    local file="$1"
    local chunk_size="${2:-1000}"
    local line_count=0
    local chunk_buffer=""

    while IFS= read -r line; do
        chunk_buffer+="$line"$'\n'
        ((line_count++))

        if ((line_count >= chunk_size)); then
            process_chunk "$chunk_buffer"
            chunk_buffer=""
            line_count=0
        fi
    done < "$file"

    # Process remaining
    [[ -n "$chunk_buffer" ]] && process_chunk "$chunk_buffer"
}

# Memory-efficient array operations
efficient_array_handling() {
    # BAD: Store everything
    local -a all_results=()
    for file in *.txt; do
        all_results+=("$(process_file "$file")")
    done
    printf '%s\n' "${all_results[@]}"

    # GOOD: Stream results
    for file in *.txt; do
        process_file "$file"
    done
}

# Clear variables when done
cleanup_memory() {
    # Unset large variables
    unset large_array
    unset huge_string

    # Clear arrays
    array=()

    # For associative arrays
    for key in "${!hash[@]}"; do
        unset hash["$key"]
    done
}

# Monitor memory usage
monitor_memory() {
    local pid="${1:-$$}"

    while kill -0 "$pid" 2>/dev/null; do
        ps -o pid,vsz,rss,comm -p "$pid"
        sleep 1
    done
}

# Limit memory usage
limit_memory() {
    # Use ulimit to prevent runaway memory usage
    ulimit -v 1048576  # 1GB virtual memory limit

    # Or use cgroups
    cgcreate -g memory:/limited_shell
    echo $((512*1024*1024)) > /sys/fs/cgroup/memory/limited_shell/memory.limit_in_bytes
    cgexec -g memory:limited_shell "$@"
}
```

## I/O Optimization

### Efficient File Operations

```bash
#!/usr/bin/env bash
# io_optimization.sh - Fast file handling

# Buffered I/O
buffered_write() {
    local buffer=""
    local buffer_size=0
    local max_buffer=8192

    while IFS= read -r line; do
        buffer+="$line"$'\n'
        buffer_size=$((buffer_size + ${#line} + 1))

        if ((buffer_size >= max_buffer)); then
            printf '%s' "$buffer"
            buffer=""
            buffer_size=0
        fi
    done

    # Flush remaining
    [[ -n "$buffer" ]] && printf '%s' "$buffer"
}

# Minimize file system calls
optimize_file_operations() {
    # BAD: Multiple writes
    for i in {1..1000}; do
        echo "Line $i" >> output.txt
    done

    # GOOD: Single write
    {
        for i in {1..1000}; do
            echo "Line $i"
        done
    } > output.txt

    # BETTER: Build string first if small enough
    output=""
    for i in {1..1000}; do
        output+="Line $i"$'\n'
    done
    echo "$output" > output.txt
}

# Use memory-mapped files (via /dev/shm)
use_memory_fs() {
    local temp_file="/dev/shm/temp_$$"
    trap "rm -f $temp_file" EXIT

    # Process in memory
    process_data > "$temp_file"

    # Only write to disk once
    mv "$temp_file" final_output.txt
}

# Efficient file reading patterns
read_patterns() {
    # Read entire file at once (small files only)
    content=$(<file.txt)

    # Read in blocks
    while IFS= read -r -n 4096 block; do
        process_block "$block"
    done < file.txt

    # Binary file reading
    while IFS= read -r -d '' -n 4096 block; do
        process_binary "$block"
    done < binary.dat
}

# Optimize disk access patterns
sequential_access() {
    # BAD: Random access
    for i in $(shuf -i 1-1000); do
        sed -n "${i}p" huge_file.txt
    done

    # GOOD: Sequential access
    awk 'NR >= 1 && NR <= 1000 {lines[NR] = $0} END {
        for (i = 1; i <= 1000; i++) print lines[i]
    }' huge_file.txt
}
```

## Caching Strategies

### Implementing Caches

```bash
#!/usr/bin/env bash
# caching.sh - Remember expensive operations

# Simple file-based cache
file_cache() {
    local cache_dir="${HOME}/.cache/myscript"
    mkdir -p "$cache_dir"

    get_cached() {
        local key="$1"
        local cache_file="${cache_dir}/$(echo -n "$key" | md5sum | cut -d' ' -f1)"
        local max_age="${2:-3600}"  # Default 1 hour

        if [[ -f "$cache_file" ]]; then
            local age=$(( $(date +%s) - $(stat -f %m "$cache_file" 2>/dev/null || stat -c %Y "$cache_file") ))
            if (( age < max_age )); then
                cat "$cache_file"
                return 0
            fi
        fi
        return 1
    }

    set_cache() {
        local key="$1"
        local value="$2"
        local cache_file="${cache_dir}/$(echo -n "$key" | md5sum | cut -d' ' -f1)"
        echo "$value" > "$cache_file"
    }

    # Usage
    if ! result=$(get_cached "expensive_operation" 3600); then
        result=$(expensive_operation)
        set_cache "expensive_operation" "$result"
    fi
    echo "$result"
}

# Memory cache using associative array
declare -A mem_cache
declare -A mem_cache_time

memory_cache() {
    get_mem_cached() {
        local key="$1"
        local max_age="${2:-60}"

        if [[ -n "${mem_cache[$key]}" ]]; then
            local age=$(( $(date +%s) - ${mem_cache_time[$key]:-0} ))
            if (( age < max_age )); then
                echo "${mem_cache[$key]}"
                return 0
            fi
        fi
        return 1
    }

    set_mem_cache() {
        local key="$1"
        local value="$2"
        mem_cache[$key]="$value"
        mem_cache_time[$key]=$(date +%s)
    }

    # Clear old entries periodically
    clean_mem_cache() {
        local now=$(date +%s)
        local max_age="${1:-3600}"

        for key in "${!mem_cache_time[@]}"; do
            local age=$(( now - mem_cache_time[$key] ))
            if (( age > max_age )); then
                unset mem_cache[$key]
                unset mem_cache_time[$key]
            fi
        done
    }
}

# Persistent cache with SQLite
sqlite_cache() {
    local db="${HOME}/.cache/script_cache.db"

    # Initialize
    sqlite3 "$db" "CREATE TABLE IF NOT EXISTS cache (
        key TEXT PRIMARY KEY,
        value TEXT,
        timestamp INTEGER
    )"

    get_sqlite_cached() {
        local key="$1"
        local max_age="${2:-3600}"

        sqlite3 "$db" "
            SELECT value FROM cache
            WHERE key = '$key'
            AND (strftime('%s', 'now') - timestamp) < $max_age
        "
    }

    set_sqlite_cache() {
        local key="$1"
        local value="$2"

        sqlite3 "$db" "
            INSERT OR REPLACE INTO cache (key, value, timestamp)
            VALUES ('$key', '$value', strftime('%s', 'now'))
        "
    }
}

# Computation cache with memoization
memoize() {
    local func="$1"
    local cache_var="memo_${func}"
    declare -gA "$cache_var"

    eval "
    ${func}_memoized() {
        local key=\"\$*\"
        local cache_ref=\"${cache_var}[\$key]\"

        if [[ -n \"\${!cache_ref}\" ]]; then
            echo \"\${!cache_ref}\"
        else
            local result=\$(${func} \"\$@\")
            eval \"${cache_var}[\\\$key]=\\\$result\"
            echo \"\$result\"
        fi
    }
    "
}
```

## Benchmarking and Profiling

### Performance Measurement

```bash
#!/usr/bin/env bash
# benchmarking.sh - Measure to improve

# Comprehensive benchmark suite
benchmark_suite() {
    local iterations="${1:-100}"

    # Time measurement functions
    benchmark() {
        local name="$1"
        shift
        local start=$(date +%s%N)

        for ((i=0; i<iterations; i++)); do
            "$@" >/dev/null 2>&1
        done

        local end=$(date +%s%N)
        local duration=$(( (end - start) / 1000000 ))
        local avg=$(( duration / iterations ))

        printf "%-30s: %6dms total, %4dms avg\n" "$name" "$duration" "$avg"
    }

    # Compare different approaches
    echo "String Operations Benchmark ($iterations iterations)"
    echo "================================================"

    test_string="The quick brown fox jumps over the lazy dog"

    benchmark "External (tr)" sh -c "echo '$test_string' | tr 'a-z' 'A-Z'"
    benchmark "Parameter expansion" bash -c "echo \${test_string^^}"
    benchmark "Awk" sh -c "echo '$test_string' | awk '{print toupper(\$0)}'"
    benchmark "Sed" sh -c "echo '$test_string' | sed 's/.*/\U&/'"

    echo -e "\nFile Operations Benchmark"
    echo "================================================"

    # Create test file
    seq 1 10000 > /tmp/test_$$.txt
    trap "rm -f /tmp/test_$$.txt" EXIT

    benchmark "Cat | grep" sh -c "cat /tmp/test_$$.txt | grep '100'"
    benchmark "Grep direct" sh -c "grep '100' /tmp/test_$$.txt"
    benchmark "Awk" sh -c "awk '/100/' /tmp/test_$$.txt"
    benchmark "Sed" sh -c "sed -n '/100/p' /tmp/test_$$.txt"
}

# Profile script execution
profile_script() {
    local script="$1"

    # Create instrumented version
    awk '
    /^[^#]/ && !/^[[:space:]]*$/ {
        printf "echo \"[$(date +%%s.%%N)] Line %d\" >&2\n", NR
    }
    {print}
    ' "$script" > "${script}.prof"

    # Run and collect timing
    bash "${script}.prof" 2>&1 | \
        grep "^\[" | \
        awk '{
            if (prev) {
                diff = $1 - prev
                printf "%.6f seconds: lines %d-%d\n", diff, prev_line, $3
            }
            prev = $1
            prev_line = $3
        }' | \
        sort -rn | \
        head -20

    rm -f "${script}.prof"
}

# Resource usage monitoring
monitor_resources() {
    local pid="${1:-$$}"
    local interval="${2:-0.1}"

    echo "Time,CPU%,MEM%,VSZ,RSS"

    while kill -0 "$pid" 2>/dev/null; do
        ps -o %cpu,%mem,vsz,rss -p "$pid" | tail -n1 | \
            awk -v time="$(date +%s.%N)" '{print time","$1","$2","$3","$4}'
        sleep "$interval"
    done
}
```

## Real-World Optimization Example

### Before and After

```bash
#!/usr/bin/env bash
# optimization_example.sh - A complete optimization

# BEFORE: Slow version (takes minutes)
process_logs_slow() {
    local log_dir="$1"
    local output_file="report.txt"

    > "$output_file"

    for log_file in "$log_dir"/*.log; do
        echo "Processing $log_file..." >> "$output_file"

        # Count errors
        error_count=$(cat "$log_file" | grep ERROR | wc -l)
        echo "Errors: $error_count" >> "$output_file"

        # Count warnings
        warning_count=$(cat "$log_file" | grep WARNING | wc -l)
        echo "Warnings: $warning_count" >> "$output_file"

        # Get unique IPs
        unique_ips=$(cat "$log_file" | grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | sort | uniq | wc -l)
        echo "Unique IPs: $unique_ips" >> "$output_file"

        # Find top errors
        echo "Top errors:" >> "$output_file"
        cat "$log_file" | grep ERROR | head -10 >> "$output_file"
    done
}

# AFTER: Optimized version (takes seconds)
process_logs_fast() {
    local log_dir="$1"
    local output_file="report.txt"

    # Process all files in parallel with single pass
    find "$log_dir" -name "*.log" -print0 | \
        xargs -0 -P 4 -I {} bash -c '
            awk -v file="{}" '\''
                BEGIN {errors=0; warnings=0}
                /ERROR/ {errors++; if (errors <= 10) top_errors[errors] = $0}
                /WARNING/ {warnings++}
                match($0, /[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+/) {ips[substr($0, RSTART, RLENGTH)]++}
                END {
                    print "Processing", file
                    print "Errors:", errors
                    print "Warnings:", warnings
                    print "Unique IPs:", length(ips)
                    print "Top errors:"
                    for (i=1; i<=10 && i<=errors; i++) print top_errors[i]
                    print ""
                }
            '\'' "{}"
        ' > "$output_file"
}

# Performance comparison
compare_performance() {
    echo "Testing slow version..."
    time process_logs_slow /var/log

    echo -e "\nTesting fast version..."
    time process_logs_fast /var/log

    # Results:
    # Slow: 2m 34s
    # Fast: 0m 3s
    # Speedup: 51x
}
```

Performance optimization in shell scripts is about understanding where time is spent (usually forking processes) and finding ways to do less of that. Remember: the fastest code is the code that doesn't run. The second fastest is the code that runs once instead of a thousand times. Master these techniques, and your shell scripts will be just fast enough that nobody rewrites them in Python. Usually.

---

*Next Chapter: Data Engineering with Shells (Where We Process Terabytes with Text Tools)*