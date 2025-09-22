# Chapter 16: Data Engineering with Shells

> "We use Spark for big data processing." "How big?" "About 10GB." "So... grep?" - Data Platform Team Meeting, 2025

In the age of "big data," where every startup claims to process petabytes and every developer thinks they need Hadoop, shell scripts quietly process most of the world's actual data. This chapter covers how to use Unix tools for data engineering tasks that would make a data scientist reach for Pandas, but faster and with less memory.

## Stream Processing: The Unix Way

### Processing Large Files Without Loading Them

```bash
#!/usr/bin/env bash
# stream_processing.sh - Handling data bigger than RAM

# Process a 100GB CSV file
process_huge_csv() {
    local input_file="$1"
    local output_file="$2"

    # Never do this - loads entire file!
    # data=$(cat "$input_file")

    # Stream processing with awk
    awk -F',' '
        BEGIN {
            OFS = ","
            print "id", "processed_value", "category"
        }
        NR > 1 {  # Skip header
            # Process each line as it comes
            processed = $2 * 1.1
            category = ($3 > 100) ? "high" : "low"
            print $1, processed, category
        }
    ' "$input_file" > "$output_file"
}

# Parallel stream processing
parallel_stream_process() {
    local input_file="$1"
    local num_workers="${2:-4}"

    # Split input stream to multiple workers
    cat "$input_file" | \
        parallel --pipe --block 100M -j "$num_workers" \
        'awk -F"," "{sum+=\$3; count++} END {print sum, count}"' | \
        awk '{total_sum+=$1; total_count+=$2} END {
            print "Average:", total_sum/total_count
        }'
}

# Sliding window processing
sliding_window() {
    local window_size="${1:-60}"  # 60 seconds
    local time_column="${2:-1}"
    local value_column="${3:-2}"

    awk -v window="$window_size" -v tc="$time_column" -v vc="$value_column" '
        {
            time = $tc
            value = $vc

            # Add to window
            times[NR] = time
            values[NR] = value

            # Remove old entries
            while (NR > 1 && time - times[NR - window] > window) {
                delete times[NR - window]
                delete values[NR - window]
            }

            # Calculate window metrics
            sum = 0
            count = 0
            for (i in values) {
                sum += values[i]
                count++
            }

            if (count > 0) {
                print time, sum/count, count
            }
        }
    '
}

# Real-time log processing
tail_process() {
    tail -F /var/log/app.log | \
        grep --line-buffered ERROR | \
        awk '{
            # Extract timestamp and error message
            match($0, /\[([^\]]+)\] ERROR: (.*)/, arr)
            timestamp = arr[1]
            error = arr[2]

            # Count errors by type
            errors[error]++

            # Print running stats every 100 errors
            if (NR % 100 == 0) {
                print "=== Error Summary at", timestamp, "==="
                for (e in errors) {
                    print e":", errors[e]
                }
            }
        }'
}
```

## ETL Pipelines: Extract, Transform, Load

### Building Data Pipelines

```bash
#!/usr/bin/env bash
# etl_pipeline.sh - Complete ETL in shell

# Extract from multiple sources
extract_data() {
    local output_dir="${1:-./raw_data}"
    mkdir -p "$output_dir"

    # Extract from databases
    echo "Extracting from PostgreSQL..."
    psql -h db.server -U user -d database \
        -c "COPY (SELECT * FROM users WHERE created_at > NOW() - INTERVAL '1 day') TO STDOUT CSV HEADER" \
        > "$output_dir/users.csv"

    # Extract from APIs
    echo "Extracting from REST API..."
    curl -s "https://api.example.com/data" | \
        jq -r '.items[] | [.id, .name, .value] | @csv' \
        > "$output_dir/api_data.csv"

    # Extract from S3
    echo "Extracting from S3..."
    aws s3 sync s3://bucket/data/ "$output_dir/" \
        --exclude "*" --include "*.json"

    # Extract from logs
    echo "Extracting from logs..."
    zgrep '"status":200' /var/log/nginx/*.gz | \
        jq -r '[.timestamp, .user_id, .path, .response_time] | @csv' \
        > "$output_dir/access_logs.csv"
}

# Transform data
transform_data() {
    local input_dir="${1:-./raw_data}"
    local output_dir="${2:-./processed_data}"
    mkdir -p "$output_dir"

    # Clean and normalize CSV
    transform_csv() {
        local input="$1"
        local output="$2"

        awk -F',' '
            BEGIN {OFS=","}
            NR == 1 {
                # Normalize headers
                for (i=1; i<=NF; i++) {
                    gsub(/[^a-zA-Z0-9_]/, "_", $i)
                    $i = tolower($i)
                }
                print
            }
            NR > 1 {
                # Clean data
                for (i=1; i<=NF; i++) {
                    gsub(/^[[:space:]]+|[[:space:]]+$/, "", $i)  # Trim
                    gsub(/"/, "", $i)  # Remove quotes
                    if ($i == "NULL" || $i == "null") $i = ""  # Normalize nulls
                }

                # Validate and transform
                if ($3 ~ /^[0-9]+$/ && $4 ~ /^[0-9.]+$/) {
                    $5 = sprintf("%.2f", $3 * $4)  # Calculate new field
                    print
                }
            }
        ' "$input" > "$output"
    }

    # Process all CSV files
    for csv in "$input_dir"/*.csv; do
        basename=$(basename "$csv")
        transform_csv "$csv" "$output_dir/cleaned_$basename"
    done

    # Aggregate data
    aggregate_metrics() {
        cat "$output_dir"/cleaned_*.csv | \
            awk -F',' '
                NR > 1 {
                    date = substr($1, 1, 10)
                    daily[date] += $3
                    count[date]++
                }
                END {
                    print "date,total,average,count"
                    for (d in daily) {
                        printf "%s,%.2f,%.2f,%d\n", d, daily[d], daily[d]/count[d], count[d]
                    }
                }
            ' | sort > "$output_dir/daily_aggregates.csv"
    }

    aggregate_metrics
}

# Load to destination
load_data() {
    local input_dir="${1:-./processed_data}"

    # Load to PostgreSQL
    load_to_postgres() {
        local file="$1"
        local table="$2"

        psql -h db.server -U user -d warehouse << EOF
            BEGIN;

            -- Create staging table
            CREATE TEMP TABLE ${table}_staging (LIKE $table INCLUDING ALL);

            -- Load data
            \COPY ${table}_staging FROM '$file' CSV HEADER;

            -- Merge into main table
            INSERT INTO $table
            SELECT * FROM ${table}_staging
            ON CONFLICT (id) DO UPDATE SET
                updated_at = EXCLUDED.updated_at,
                value = EXCLUDED.value;

            COMMIT;
EOF
    }

    # Load to Elasticsearch
    load_to_elasticsearch() {
        local file="$1"
        local index="$2"

        # Convert CSV to JSON and bulk load
        awk -F',' '
            NR == 1 {
                split($0, headers, ",")
                next
            }
            {
                printf "{\"index\":{\"_index\":\"%s\"}}\n", index
                printf "{"
                for (i=1; i<=NF; i++) {
                    printf "\"%s\":\"%s\"", headers[i], $i
                    if (i < NF) printf ","
                }
                printf "}\n"
            }
        ' "$file" | \
        curl -X POST "http://elasticsearch:9200/_bulk" \
            -H "Content-Type: application/json" \
            --data-binary @-
    }

    # Load all processed files
    for file in "$input_dir"/*.csv; do
        table_name=$(basename "$file" .csv)
        load_to_postgres "$file" "$table_name"
        load_to_elasticsearch "$file" "data-$(date +%Y.%m)"
    done
}

# Run complete ETL pipeline
run_etl_pipeline() {
    echo "Starting ETL pipeline..."

    extract_data ./raw_data
    transform_data ./raw_data ./processed_data
    load_data ./processed_data

    echo "ETL pipeline completed"
}
```

## JSON and Structured Data Processing

### Advanced JSON Manipulation

```bash
#!/usr/bin/env bash
# json_processing.sh - jq mastery

# Complex JSON transformations
process_nested_json() {
    local input_file="$1"

    jq '
        # Flatten nested structure
        .users | map({
            id: .id,
            name: .profile.name,
            email: .contact.email,
            age: .profile.age,
            created: .timestamps.created,
            tags: .tags | join(","),
            address: "\(.address.street), \(.address.city), \(.address.country)",
            scores: .scores | add / length  # Average
        }) |
        # Filter and sort
        map(select(.age >= 18)) |
        sort_by(.created) |
        # Group by attribute
        group_by(.address | split(", ")[2]) |
        map({
            city: .[0].address | split(", ")[2],
            count: length,
            avg_age: (map(.age) | add / length),
            users: map(.name)
        })
    ' "$input_file"
}

# JSON streaming for large files
stream_json_processing() {
    # Process JSON array elements one at a time
    jq -c '.[]' large_array.json | \
        while IFS= read -r item; do
            # Process each item
            echo "$item" | jq '{
                id: .id,
                processed: true,
                timestamp: now
            }'
        done
}

# Join JSON data
json_join() {
    local file1="$1"
    local file2="$2"
    local key="$3"

    jq -s --arg key "$key" '
        .[0] as $left |
        .[1] as $right |
        ($right | INDEX(.[$key])) as $lookup |
        $left | map(. + ($lookup[.[$key]] // {}))
    ' "$file1" "$file2"
}

# Convert between formats
json_to_csv() {
    jq -r '
        # Extract headers
        (.[0] | keys_unsorted) as $keys |
        # Output headers
        $keys | @csv,
        # Output data
        (.[] | [.[$keys[]]] | @csv)
    '
}

csv_to_json() {
    awk -F',' '
        NR == 1 {
            split($0, headers, ",")
            next
        }
        {
            printf "{"
            for (i=1; i<=NF; i++) {
                printf "\"%s\":\"%s\"", headers[i], $i
                if (i < NF) printf ","
            }
            printf "}\n"
        }
    ' | jq -s '.'
}

# JSON schema validation
validate_json_schema() {
    local data_file="$1"
    local schema_file="$2"

    # Using jq for basic validation
    jq --argfile schema "$schema_file" '
        def validate_type($type):
            if $type == "string" then type == "string"
            elif $type == "number" then type == "number"
            elif $type == "boolean" then type == "boolean"
            elif $type == "array" then type == "array"
            elif $type == "object" then type == "object"
            else true
            end;

        . as $data |
        $schema.properties | to_entries | map(
            .key as $prop |
            .value as $spec |
            if $spec.required and (not ($data | has($prop))) then
                {error: "\($prop) is required"}
            elif $data[$prop] and (not ($data[$prop] | validate_type($spec.type))) then
                {error: "\($prop) has wrong type"}
            else
                empty
            end
        )
    ' "$data_file"
}
```

## SQL with Shell Tools

### SQLite for Data Analysis

```bash
#!/usr/bin/env bash
# sqlite_analytics.sh - SQL in the shell

# Import CSV to SQLite
csv_to_sqlite() {
    local csv_file="$1"
    local db_file="${2:-data.db}"
    local table_name="${3:-data}"

    sqlite3 "$db_file" << EOF
.mode csv
.import $csv_file $table_name
.schema $table_name
EOF
}

# Run analytics queries
run_analytics() {
    local db_file="$1"

    sqlite3 -header -column "$db_file" << 'EOF'
-- Daily aggregates
CREATE TEMPORARY VIEW daily_stats AS
SELECT
    DATE(timestamp) as date,
    COUNT(*) as total_events,
    COUNT(DISTINCT user_id) as unique_users,
    AVG(value) as avg_value,
    MAX(value) as max_value,
    MIN(value) as min_value
FROM events
GROUP BY DATE(timestamp);

-- User cohort analysis
WITH cohorts AS (
    SELECT
        user_id,
        DATE(MIN(timestamp), 'start of month') as cohort_month
    FROM events
    GROUP BY user_id
),
cohort_sizes AS (
    SELECT
        cohort_month,
        COUNT(DISTINCT user_id) as cohort_size
    FROM cohorts
    GROUP BY cohort_month
),
retention AS (
    SELECT
        c.cohort_month,
        DATE(e.timestamp, 'start of month') as activity_month,
        COUNT(DISTINCT e.user_id) as active_users
    FROM events e
    JOIN cohorts c ON e.user_id = c.user_id
    GROUP BY c.cohort_month, activity_month
)
SELECT
    r.cohort_month,
    r.activity_month,
    r.active_users,
    cs.cohort_size,
    ROUND(100.0 * r.active_users / cs.cohort_size, 2) as retention_rate
FROM retention r
JOIN cohort_sizes cs ON r.cohort_month = cs.cohort_month
ORDER BY r.cohort_month, r.activity_month;

-- Moving averages
SELECT
    date,
    value,
    AVG(value) OVER (
        ORDER BY date
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) as moving_avg_7day
FROM daily_stats;

-- Percentile calculations
WITH ordered_values AS (
    SELECT
        value,
        ROW_NUMBER() OVER (ORDER BY value) as row_num,
        COUNT(*) OVER () as total_rows
    FROM events
)
SELECT
    MAX(CASE WHEN row_num <= total_rows * 0.50 THEN value END) as median,
    MAX(CASE WHEN row_num <= total_rows * 0.95 THEN value END) as p95,
    MAX(CASE WHEN row_num <= total_rows * 0.99 THEN value END) as p99
FROM ordered_values;
EOF
}

# Export results
export_results() {
    local db_file="$1"
    local query="$2"
    local output_file="$3"

    # CSV export
    sqlite3 -csv "$db_file" "$query" > "$output_file"

    # JSON export
    sqlite3 "$db_file" "$query" | \
        awk -F'|' 'NR==1 {split($0,h,"|")} NR>1 {
            printf "{"
            for(i=1;i<=NF;i++) {
                printf "\"%s\":\"%s\"", h[i], $i
                if(i<NF) printf ","
            }
            printf "}\n"
        }' | jq -s '.'
}
```

## Time Series Data Processing

### Working with Time Series

```bash
#!/usr/bin/env bash
# timeseries.sh - Time series analysis

# Resample time series data
resample_timeseries() {
    local interval="${1:-1h}"  # 1h, 5m, 1d, etc.

    awk -v interval="$interval" '
        function parse_interval(str) {
            match(str, /([0-9]+)([smhd])/, arr)
            num = arr[1]
            unit = arr[2]
            if (unit == "s") return num
            if (unit == "m") return num * 60
            if (unit == "h") return num * 3600
            if (unit == "d") return num * 86400
            return 60  # default 1 minute
        }

        BEGIN {
            interval_seconds = parse_interval(interval)
        }

        {
            timestamp = $1
            value = $2

            # Round to interval
            bucket = int(timestamp / interval_seconds) * interval_seconds

            # Aggregate
            sum[bucket] += value
            count[bucket]++
            if (!(bucket in min) || value < min[bucket]) min[bucket] = value
            if (!(bucket in max) || value > max[bucket]) max[bucket] = value
        }

        END {
            for (bucket in sum) {
                avg = sum[bucket] / count[bucket]
                print bucket, sum[bucket], avg, min[bucket], max[bucket], count[bucket]
            }
        }
    ' | sort -n
}

# Detect anomalies
detect_anomalies() {
    local window="${1:-100}"
    local threshold="${2:-3}"  # Standard deviations

    awk -v window="$window" -v threshold="$threshold" '
        {
            values[NR] = $2
            timestamps[NR] = $1

            # Maintain rolling window
            if (NR > window) {
                delete values[NR - window - 1]
                delete timestamps[NR - window - 1]
            }

            # Calculate statistics
            sum = 0
            sum_sq = 0
            count = 0
            for (i in values) {
                sum += values[i]
                sum_sq += values[i] * values[i]
                count++
            }

            if (count > 1) {
                mean = sum / count
                variance = (sum_sq / count) - (mean * mean)
                stddev = sqrt(variance)

                # Check for anomaly
                z_score = (values[NR] - mean) / stddev
                if (abs(z_score) > threshold) {
                    print timestamps[NR], values[NR], z_score, "ANOMALY"
                }
            }
        }

        function abs(x) { return x < 0 ? -x : x }
    '
}

# Forecast using simple methods
simple_forecast() {
    local method="${1:-sma}"  # sma, ema, linear
    local period="${2:-10}"

    case "$method" in
        sma)  # Simple moving average
            awk -v period="$period" '
                {
                    values[NR % period] = $2
                    if (NR >= period) {
                        sum = 0
                        for (i=0; i<period; i++) sum += values[i]
                        forecast = sum / period
                        print $1, $2, forecast
                    } else {
                        print $1, $2, $2
                    }
                }
            '
            ;;
        ema)  # Exponential moving average
            awk -v period="$period" '
                BEGIN { alpha = 2.0 / (period + 1) }
                NR == 1 { ema = $2 }
                {
                    ema = alpha * $2 + (1 - alpha) * ema
                    print $1, $2, ema
                }
            '
            ;;
        linear)  # Linear regression
            awk '
                {
                    x[NR] = NR
                    y[NR] = $2
                    sum_x += NR
                    sum_y += $2
                    sum_xy += NR * $2
                    sum_x2 += NR * NR
                    n = NR
                }
                END {
                    slope = (n * sum_xy - sum_x * sum_y) / (n * sum_x2 - sum_x * sum_x)
                    intercept = (sum_y - slope * sum_x) / n

                    for (i=1; i<=n; i++) {
                        forecast = slope * i + intercept
                        print i, y[i], forecast
                    }

                    # Future predictions
                    for (i=n+1; i<=n+10; i++) {
                        forecast = slope * i + intercept
                        print i, "?", forecast
                    }
                }
            '
            ;;
    esac
}
```

## Log Analysis and Mining

### Advanced Log Processing

```bash
#!/usr/bin/env bash
# log_analysis.sh - Mining insights from logs

# Parse and analyze web server logs
analyze_web_logs() {
    local log_file="$1"

    # Parse common log format
    awk '
        {
            # Extract fields
            ip = $1
            timestamp = $4 " " $5
            gsub(/\[|\]/, "", timestamp)
            method = $6
            gsub(/"/, "", method)
            url = $7
            status = $9
            size = $10
            referer = $11
            user_agent = $12

            # Aggregate metrics
            requests++
            bytes += size
            status_codes[status]++
            methods[method]++
            ips[ip]++
            urls[url]++
            hours[substr(timestamp, 13, 2)]++

            # Track errors
            if (status >= 400) {
                errors++
                error_urls[url]++
            }

            # Track response times (if available)
            if (NF > 12 && $13 ~ /^[0-9.]+$/) {
                response_time = $13
                total_response_time += response_time
                if (response_time > max_response_time) {
                    max_response_time = response_time
                    slowest_request = url
                }
            }
        }

        END {
            print "=== Summary Statistics ==="
            print "Total requests:", requests
            print "Total bytes:", bytes
            print "Error rate:", sprintf("%.2f%%", 100 * errors / requests)
            print "Avg response time:", total_response_time / requests

            print "\n=== Top IPs ==="
            PROCINFO["sorted_in"] = "@val_num_desc"
            count = 0
            for (ip in ips) {
                if (++count <= 10) print ip, ips[ip]
            }

            print "\n=== Status Codes ==="
            for (status in status_codes) {
                print status, status_codes[status]
            }

            print "\n=== Hourly Distribution ==="
            for (hour=0; hour<24; hour++) {
                h = sprintf("%02d", hour)
                bar = ""
                for (i=0; i<hours[h]/100; i++) bar = bar "#"
                printf "%s: %5d %s\n", h, hours[h], bar
            }

            print "\n=== Top Error URLs ==="
            PROCINFO["sorted_in"] = "@val_num_desc"
            count = 0
            for (url in error_urls) {
                if (++count <= 10) print error_urls[url], url
            }
        }
    ' "$log_file"
}

# Session analysis
analyze_sessions() {
    local log_file="$1"
    local session_timeout="${2:-1800}"  # 30 minutes

    awk -v timeout="$session_timeout" '
        {
            ip = $1
            timestamp = mktime(gensub(/[\/:]/, " ", "g", substr($4, 2)))

            if (ip in last_seen) {
                if (timestamp - last_seen[ip] > timeout) {
                    # New session
                    session_count[ip]++
                    session_id = ip "-" session_count[ip]
                    session_start[session_id] = timestamp
                }
            } else {
                # First session for this IP
                session_count[ip] = 1
                session_id = ip "-1"
                session_start[session_id] = timestamp
            }

            last_seen[ip] = timestamp
            current_session[ip] = session_id

            # Track session metrics
            session_requests[current_session[ip]]++
            session_end[current_session[ip]] = timestamp
        }

        END {
            total_sessions = 0
            total_duration = 0
            total_requests = 0

            for (sid in session_start) {
                total_sessions++
                duration = session_end[sid] - session_start[sid]
                total_duration += duration
                total_requests += session_requests[sid]

                if (duration > max_duration) {
                    max_duration = duration
                    longest_session = sid
                }
            }

            print "Total sessions:", total_sessions
            print "Avg session duration:", total_duration / total_sessions, "seconds"
            print "Avg requests per session:", total_requests / total_sessions
            print "Longest session:", longest_session, "(" max_duration "s)"
        }
    ' "$log_file"
}

# Error pattern mining
mine_error_patterns() {
    local log_file="$1"

    grep -i error "$log_file" | \
        sed -E 's/[0-9]+/NUM/g; s/[a-f0-9]{8}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{12}/UUID/g' | \
        sort | uniq -c | sort -rn | head -20
}
```

## Data Quality and Validation

### Data Quality Checks

```bash
#!/usr/bin/env bash
# data_quality.sh - Ensuring data integrity

# Comprehensive data validation
validate_dataset() {
    local file="$1"
    local delimiter="${2:-,}"

    awk -F"$delimiter" '
        BEGIN {
            print "=== Data Quality Report ==="
        }

        NR == 1 {
            expected_fields = NF
            for (i=1; i<=NF; i++) headers[i] = $i
        }

        NR > 1 {
            records++

            # Check field count
            if (NF != expected_fields) {
                field_errors++
                if (field_errors <= 5) {
                    print "Field count error on line", NR, ":", NF, "fields (expected", expected_fields ")"
                }
            }

            # Check each field
            for (i=1; i<=NF; i++) {
                # Empty values
                if ($i == "" || $i ~ /^[[:space:]]*$/) {
                    empty[i]++
                    total_empty++
                }

                # Track field types
                if ($i ~ /^-?[0-9]+$/) {
                    integer[i]++
                } else if ($i ~ /^-?[0-9]*\.[0-9]+$/) {
                    float[i]++
                } else if ($i ~ /^[0-9]{4}-[0-9]{2}-[0-9]{2}/) {
                    date[i]++
                } else {
                    string[i]++
                }

                # Track unique values (for small cardinality)
                if (length(unique[i]) < 1000) {
                    unique[i][$i] = 1
                }

                # Min/Max for numeric fields
                if ($i ~ /^-?[0-9.]+$/) {
                    val = $i + 0
                    if (!(i in min_val) || val < min_val[i]) min_val[i] = val
                    if (!(i in max_val) || val > max_val[i]) max_val[i] = val
                    sum[i] += val
                    sum_sq[i] += val * val
                    numeric_count[i]++
                }
            }
        }

        END {
            print "Total records:", records
            print "Field count errors:", field_errors
            print "Total empty values:", total_empty

            print "\n=== Field Analysis ==="
            for (i=1; i<=expected_fields; i++) {
                print "\nField", i, "(" headers[i] "):"
                print "  Empty:", empty[i]+0, "(" sprintf("%.1f%%", 100*empty[i]/records) ")"
                print "  Unique values:", length(unique[i])

                # Determine likely type
                if (integer[i] > records * 0.9) {
                    print "  Type: INTEGER"
                } else if ((integer[i] + float[i]) > records * 0.9) {
                    print "  Type: NUMERIC"
                } else if (date[i] > records * 0.9) {
                    print "  Type: DATE"
                } else {
                    print "  Type: STRING"
                }

                # Stats for numeric fields
                if (numeric_count[i] > 0) {
                    mean = sum[i] / numeric_count[i]
                    variance = (sum_sq[i] / numeric_count[i]) - (mean * mean)
                    stddev = sqrt(variance > 0 ? variance : 0)
                    print "  Min:", min_val[i]
                    print "  Max:", max_val[i]
                    print "  Mean:", mean
                    print "  StdDev:", stddev
                }

                # Show sample values for high-cardinality fields
                if (length(unique[i]) > 10) {
                    print "  Sample values:"
                    count = 0
                    for (val in unique[i]) {
                        if (++count <= 3) print "    -", val
                    }
                }
            }

            # Duplicate detection
            print "\n=== Duplicate Check ==="
            # Would need second pass for full duplicate detection
        }
    ' "$file"
}

# Data deduplication
deduplicate_data() {
    local file="$1"
    local key_columns="${2:-1}"  # Comma-separated column numbers

    awk -F',' -v keys="$key_columns" '
        BEGIN {
            split(keys, key_cols, ",")
        }

        NR == 1 {
            print  # Keep header
            next
        }

        {
            # Build composite key
            key = ""
            for (i in key_cols) {
                key = key "|" $key_cols[i]
            }

            # Only output first occurrence
            if (!(key in seen)) {
                seen[key] = 1
                print
            } else {
                duplicates++
            }
        }

        END {
            print "Removed", duplicates, "duplicate records" > "/dev/stderr"
        }
    '
}
```

## Real-World Data Pipeline Example

### Complete Analytics Pipeline

```bash
#!/usr/bin/env bash
# analytics_pipeline.sh - Production data pipeline

main() {
    local date="${1:-$(date -d yesterday +%Y-%m-%d)}"

    echo "Running analytics pipeline for $date"

    # Stage 1: Extract
    extract_clickstream_data "$date"
    extract_transaction_data "$date"
    extract_user_data "$date"

    # Stage 2: Transform
    clean_clickstream_data "$date"
    enrich_transactions "$date"
    calculate_user_metrics "$date"

    # Stage 3: Aggregate
    generate_daily_summary "$date"
    update_monthly_rollup "$date"

    # Stage 4: Load
    load_to_warehouse "$date"
    update_dashboards "$date"

    # Stage 5: Alert
    check_data_quality "$date"
    send_notifications "$date"

    echo "Pipeline completed successfully"
}

# Run pipeline with monitoring
run_with_monitoring() {
    local start_time=$(date +%s)

    # Run pipeline
    if main "$@"; then
        status="SUCCESS"
    else
        status="FAILED"
    fi

    local end_time=$(date +%s)
    local duration=$((end_time - start_time))

    # Log metrics
    echo "{
        \"pipeline\": \"analytics\",
        \"date\": \"$1\",
        \"status\": \"$status\",
        \"duration\": $duration,
        \"timestamp\": \"$(date -Iseconds)\"
    }" | tee -a pipeline_metrics.json

    # Send to monitoring
    curl -X POST "http://monitoring.internal/metrics" \
        -H "Content-Type: application/json" \
        -d "@pipeline_metrics.json"
}

# Execute
run_with_monitoring "$@"
```

Data engineering with shell scripts: proving that you don't need Spark to process data, you just need pipes, awk, and an unreasonable amount of patience. Master these techniques, and you'll process gigabytes while others are still waiting for their Jupyter notebooks to start.

---

*Next Chapter: Security and Shell Scripts (Where We Learn That eval Is Evil and Everything Is Dangerous)*