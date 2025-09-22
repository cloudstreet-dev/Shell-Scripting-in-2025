# Chapter 8: Real-World Bash Scripts

> "In theory, theory and practice are the same. In practice, they're not. In Bash scripting, they're not even in the same universe." - Every DevOps Engineer

Time to leave the ivory tower of perfect examples and enter the trenches of real-world scripting, where requirements change mid-execution, users input things you never imagined, and "it works on my machine" is both a defense and an admission of guilt.

## System Administration Scripts

### The Server Health Monitor

```bash
#!/bin/bash
# health_monitor.sh - Production server health monitoring

set -euo pipefail

# Configuration
readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly LOG_DIR="/var/log/health-monitor"
readonly CONFIG_FILE="${SCRIPT_DIR}/health-monitor.conf"
readonly ALERT_EMAIL="sysadmin@company.com"
readonly SLACK_WEBHOOK="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"

# Thresholds (override in config)
CPU_THRESHOLD=80
MEMORY_THRESHOLD=90
DISK_THRESHOLD=85
LOAD_THRESHOLD=4

# Load configuration
[[ -f "$CONFIG_FILE" ]] && source "$CONFIG_FILE"

# Ensure log directory exists
mkdir -p "$LOG_DIR"

# Logging functions
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_DIR/health-$(date +%Y%m%d).log"
}

log_error() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] ERROR: $*" | tee -a "$LOG_DIR/health-$(date +%Y%m%d).log" >&2
}

# Alert functions
send_alert() {
    local severity=$1
    local component=$2
    local message=$3

    log "ALERT [$severity] $component: $message"

    # Email alert
    if command -v mail >/dev/null 2>&1; then
        echo "$message" | mail -s "[${severity}] Health Alert: $component on $(hostname)" "$ALERT_EMAIL"
    fi

    # Slack notification
    if [[ -n "${SLACK_WEBHOOK:-}" ]]; then
        local color="warning"
        [[ "$severity" == "CRITICAL" ]] && color="danger"

        curl -X POST "$SLACK_WEBHOOK" \
            -H 'Content-Type: application/json' \
            -d "{
                \"attachments\": [{
                    \"color\": \"$color\",
                    \"title\": \"Health Alert: $component\",
                    \"text\": \"$message\",
                    \"footer\": \"$(hostname)\",
                    \"ts\": $(date +%s)
                }]
            }" 2>/dev/null || true
    fi

    # PagerDuty integration (if configured)
    if [[ -n "${PAGERDUTY_KEY:-}" ]]; then
        curl -X POST "https://events.pagerduty.com/v2/enqueue" \
            -H 'Content-Type: application/json' \
            -H "Authorization: Token token=$PAGERDUTY_KEY" \
            -d "{
                \"routing_key\": \"$PAGERDUTY_KEY\",
                \"event_action\": \"trigger\",
                \"payload\": {
                    \"summary\": \"$component: $message\",
                    \"severity\": \"$(echo "$severity" | tr '[:upper:]' '[:lower:]')\",
                    \"source\": \"$(hostname)\"
                }
            }" 2>/dev/null || true
    fi
}

# Check CPU usage
check_cpu() {
    local cpu_usage=$(top -bn2 | grep "Cpu(s)" | tail -1 | awk '{print int($2)}')

    if (( cpu_usage > CPU_THRESHOLD )); then
        send_alert "WARNING" "CPU" "CPU usage is ${cpu_usage}% (threshold: ${CPU_THRESHOLD}%)"
        return 1
    fi

    log "CPU: ${cpu_usage}% - OK"
    return 0
}

# Check memory usage
check_memory() {
    local mem_total=$(free -m | awk '/^Mem:/ {print $2}')
    local mem_used=$(free -m | awk '/^Mem:/ {print $3}')
    local mem_percent=$(( (mem_used * 100) / mem_total ))

    if (( mem_percent > MEMORY_THRESHOLD )); then
        send_alert "WARNING" "Memory" \
            "Memory usage is ${mem_percent}% (${mem_used}MB/${mem_total}MB)"
        return 1
    fi

    log "Memory: ${mem_percent}% - OK"
    return 0
}

# Check disk usage
check_disk() {
    local status=0

    while IFS= read -r line; do
        local filesystem=$(echo "$line" | awk '{print $1}')
        local usage=$(echo "$line" | awk '{print int($5)}')
        local mount=$(echo "$line" | awk '{print $6}')

        if (( usage > DISK_THRESHOLD )); then
            send_alert "WARNING" "Disk" \
                "Disk usage for $mount is ${usage}% (filesystem: $filesystem)"
            status=1
        fi
    done < <(df -h | tail -n +2 | grep -v "tmpfs\|devtmpfs\|udev")

    [[ $status -eq 0 ]] && log "Disk: All filesystems OK"
    return $status
}

# Check system load
check_load() {
    local load_1min=$(uptime | awk -F'load average:' '{print $2}' | awk '{print $1}' | tr -d ',')
    local cpu_count=$(nproc)
    local load_per_cpu=$(echo "scale=2; $load_1min / $cpu_count" | bc)

    if (( $(echo "$load_per_cpu > $LOAD_THRESHOLD" | bc -l) )); then
        send_alert "WARNING" "Load" \
            "System load is ${load_1min} (${load_per_cpu} per CPU, threshold: ${LOAD_THRESHOLD})"
        return 1
    fi

    log "Load: ${load_1min} - OK"
    return 0
}

# Check services
check_services() {
    local services=("nginx" "postgresql" "redis" "docker")
    local status=0

    for service in "${services[@]}"; do
        if systemctl is-active "$service" >/dev/null 2>&1; then
            log "Service $service: Running"
        else
            send_alert "CRITICAL" "Service" "$service is not running"
            status=1

            # Attempt restart if configured
            if [[ "${AUTO_RESTART:-false}" == "true" ]]; then
                log "Attempting to restart $service..."
                if systemctl restart "$service" 2>/dev/null; then
                    log "Successfully restarted $service"
                else
                    log_error "Failed to restart $service"
                fi
            fi
        fi
    done

    return $status
}

# Check network connectivity
check_network() {
    local hosts=("8.8.8.8" "1.1.1.1" "google.com")
    local status=0

    for host in "${hosts[@]}"; do
        if ping -c 1 -W 2 "$host" >/dev/null 2>&1; then
            log "Network check to $host: OK"
        else
            send_alert "WARNING" "Network" "Cannot reach $host"
            status=1
        fi
    done

    return $status
}

# Check SSL certificates
check_certificates() {
    local domains=("example.com" "api.example.com")
    local status=0

    for domain in "${domains[@]}"; do
        local expiry=$(echo | openssl s_client -servername "$domain" \
            -connect "${domain}:443" 2>/dev/null | \
            openssl x509 -noout -dates 2>/dev/null | \
            grep "notAfter" | cut -d= -f2)

        if [[ -n "$expiry" ]]; then
            local expiry_epoch=$(date -d "$expiry" +%s 2>/dev/null || date -j -f "%b %d %T %Y %Z" "$expiry" +%s)
            local now_epoch=$(date +%s)
            local days_until_expiry=$(( (expiry_epoch - now_epoch) / 86400 ))

            if (( days_until_expiry < 30 )); then
                send_alert "WARNING" "SSL" \
                    "Certificate for $domain expires in $days_until_expiry days"
                status=1
            else
                log "SSL certificate for $domain: $days_until_expiry days until expiry"
            fi
        else
            log_error "Could not check SSL certificate for $domain"
            status=1
        fi
    done

    return $status
}

# Main execution
main() {
    log "Starting health check on $(hostname)"

    local overall_status=0

    # Run all checks
    check_cpu || overall_status=1
    check_memory || overall_status=1
    check_disk || overall_status=1
    check_load || overall_status=1
    check_services || overall_status=1
    check_network || overall_status=1
    check_certificates || overall_status=1

    # Report overall status
    if [[ $overall_status -eq 0 ]]; then
        log "Health check completed: All systems operational"
    else
        log_error "Health check completed: Issues detected"
    fi

    # Clean up old logs (keep 30 days)
    find "$LOG_DIR" -name "health-*.log" -mtime +30 -delete

    return $overall_status
}

# Run if not sourced
if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    main "$@"
fi
```

### Automated Backup System

```bash
#!/bin/bash
# backup_system.sh - Enterprise backup solution

set -euo pipefail

# Configuration
readonly BACKUP_SOURCE_DIRS=(
    "/home"
    "/etc"
    "/var/www"
    "/opt/applications"
)

readonly BACKUP_DEST="/backup"
readonly REMOTE_BACKUP="backup-server:/remote-backup"
readonly MYSQL_BACKUP=true
readonly POSTGRES_BACKUP=true
readonly MONGODB_BACKUP=true
readonly S3_BUCKET="s3://company-backups"
readonly RETENTION_DAYS=30
readonly ENCRYPTION_KEY="/etc/backup/.encryption.key"

# Generate backup filename with timestamp
BACKUP_DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_NAME="backup_${HOSTNAME}_${BACKUP_DATE}"

# Logging
exec 1> >(tee -a "/var/log/backup/${BACKUP_NAME}.log")
exec 2>&1

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

error_exit() {
    log "ERROR: $1"
    exit 1
}

# Pre-flight checks
preflight_checks() {
    log "Running pre-flight checks..."

    # Check disk space
    local available_space=$(df "$BACKUP_DEST" | awk 'NR==2 {print $4}')
    local required_space=$(du -sc "${BACKUP_SOURCE_DIRS[@]}" 2>/dev/null | tail -1 | awk '{print $1}')

    if (( available_space < required_space * 2 )); then
        error_exit "Insufficient disk space. Required: $((required_space * 2))KB, Available: ${available_space}KB"
    fi

    # Check required tools
    local required_tools=("tar" "gzip" "rsync" "openssl")
    for tool in "${required_tools[@]}"; do
        command -v "$tool" >/dev/null || error_exit "$tool is not installed"
    done

    # Check encryption key
    [[ -f "$ENCRYPTION_KEY" ]] || error_exit "Encryption key not found"

    log "Pre-flight checks passed"
}

# Backup filesystem
backup_filesystem() {
    log "Starting filesystem backup..."

    local backup_file="${BACKUP_DEST}/${BACKUP_NAME}_filesystem.tar.gz"

    # Create backup with progress
    tar -czf - \
        --exclude="*.tmp" \
        --exclude="*/cache/*" \
        --exclude="*/node_modules/*" \
        --exclude="*/.git/*" \
        "${BACKUP_SOURCE_DIRS[@]}" 2>/dev/null |
        pv -s $(du -sb "${BACKUP_SOURCE_DIRS[@]}" 2>/dev/null | tail -1 | awk '{print $1}') |
        openssl enc -aes-256-cbc -salt -pass file:"$ENCRYPTION_KEY" \
        > "$backup_file"

    log "Filesystem backup completed: $backup_file"
}

# Backup MySQL databases
backup_mysql() {
    [[ "$MYSQL_BACKUP" == "true" ]] || return 0

    log "Starting MySQL backup..."

    local backup_file="${BACKUP_DEST}/${BACKUP_NAME}_mysql.sql.gz"

    # Get all databases
    local databases=$(mysql -N -e "SHOW DATABASES" | grep -v "information_schema\|performance_schema\|mysql\|sys")

    for db in $databases; do
        log "Backing up MySQL database: $db"
        mysqldump \
            --single-transaction \
            --routines \
            --triggers \
            --events \
            --add-drop-database \
            --databases "$db" |
            gzip |
            openssl enc -aes-256-cbc -salt -pass file:"$ENCRYPTION_KEY" \
            >> "$backup_file"
    done

    log "MySQL backup completed: $backup_file"
}

# Backup PostgreSQL databases
backup_postgresql() {
    [[ "$POSTGRES_BACKUP" == "true" ]] || return 0

    log "Starting PostgreSQL backup..."

    local backup_file="${BACKUP_DEST}/${BACKUP_NAME}_postgresql.sql.gz"

    # Backup all databases
    sudo -u postgres pg_dumpall |
        gzip |
        openssl enc -aes-256-cbc -salt -pass file:"$ENCRYPTION_KEY" \
        > "$backup_file"

    log "PostgreSQL backup completed: $backup_file"
}

# Backup MongoDB
backup_mongodb() {
    [[ "$MONGODB_BACKUP" == "true" ]] || return 0

    log "Starting MongoDB backup..."

    local backup_dir="${BACKUP_DEST}/${BACKUP_NAME}_mongodb"

    mongodump --out "$backup_dir" 2>/dev/null

    tar -czf - "$backup_dir" |
        openssl enc -aes-256-cbc -salt -pass file:"$ENCRYPTION_KEY" \
        > "${backup_dir}.tar.gz.enc"

    rm -rf "$backup_dir"

    log "MongoDB backup completed: ${backup_dir}.tar.gz.enc"
}

# Sync to remote server
sync_remote() {
    log "Syncing to remote backup server..."

    rsync -avz --progress \
        "${BACKUP_DEST}/${BACKUP_NAME}"* \
        "$REMOTE_BACKUP/" ||
        log "WARNING: Remote sync failed"
}

# Upload to S3
upload_s3() {
    if command -v aws >/dev/null 2>&1; then
        log "Uploading to S3..."

        for file in "${BACKUP_DEST}/${BACKUP_NAME}"*; do
            aws s3 cp "$file" "$S3_BUCKET/$(date +%Y/%m/%d)/" \
                --storage-class GLACIER \
                --metadata "hostname=$HOSTNAME,date=$BACKUP_DATE" ||
                log "WARNING: S3 upload failed for $file"
        done
    fi
}

# Clean old backups
cleanup_old_backups() {
    log "Cleaning up old backups..."

    # Local cleanup
    find "$BACKUP_DEST" -name "backup_${HOSTNAME}_*" -mtime +$RETENTION_DAYS -delete

    # Remote cleanup
    ssh backup-server "find /remote-backup -name 'backup_${HOSTNAME}_*' -mtime +$RETENTION_DAYS -delete" ||
        log "WARNING: Remote cleanup failed"

    # S3 lifecycle is handled by bucket policy
}

# Verify backup
verify_backup() {
    log "Verifying backup integrity..."

    for file in "${BACKUP_DEST}/${BACKUP_NAME}"*; do
        if openssl enc -aes-256-cbc -d -salt -pass file:"$ENCRYPTION_KEY" -in "$file" |
           gzip -t 2>/dev/null; then
            log "Verification passed: $file"
        else
            error_exit "Verification failed: $file"
        fi
    done
}

# Send notification
send_notification() {
    local status=$1
    local message=$2

    # Email notification
    echo "$message" | mail -s "Backup ${status}: ${HOSTNAME}" admin@company.com

    # Slack notification
    if [[ -n "${SLACK_WEBHOOK:-}" ]]; then
        curl -X POST "$SLACK_WEBHOOK" \
            -H 'Content-Type: application/json' \
            -d "{\"text\": \"Backup ${status} on ${HOSTNAME}: ${message}\"}" \
            2>/dev/null || true
    fi
}

# Main backup process
main() {
    local start_time=$(date +%s)

    trap 'send_notification "FAILED" "Backup failed with error"' ERR

    log "Starting backup process..."

    preflight_checks
    backup_filesystem
    backup_mysql
    backup_postgresql
    backup_mongodb
    verify_backup
    sync_remote
    upload_s3
    cleanup_old_backups

    local end_time=$(date +%s)
    local duration=$(( (end_time - start_time) / 60 ))

    log "Backup completed successfully in ${duration} minutes"
    send_notification "SUCCESS" "Backup completed in ${duration} minutes"
}

# Run main function
main "$@"
```

## Development and Build Scripts

### CI/CD Pipeline Script

```bash
#!/bin/bash
# cicd_pipeline.sh - Complete CI/CD automation

set -euo pipefail

# Configuration
readonly PROJECT_ROOT="$(git rev-parse --show-toplevel 2>/dev/null || pwd)"
readonly BUILD_DIR="${PROJECT_ROOT}/build"
readonly DEPLOY_ENV="${1:-staging}"
readonly GIT_BRANCH=$(git rev-parse --abbrev-ref HEAD)
readonly GIT_COMMIT=$(git rev-parse --short HEAD)
readonly DOCKER_REGISTRY="registry.company.com"
readonly DOCKER_IMAGE="${DOCKER_REGISTRY}/app:${GIT_COMMIT}"

# Color codes for output
readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly YELLOW='\033[1;33m'
readonly NC='\033[0m' # No Color

# Logging functions
log_info() { echo -e "${GREEN}[INFO]${NC} $*"; }
log_warn() { echo -e "${YELLOW}[WARN]${NC} $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*" >&2; }

# Step tracking
declare -a STEPS=()
declare -i CURRENT_STEP=0

start_step() {
    CURRENT_STEP=$((CURRENT_STEP + 1))
    STEPS+=("$1")
    echo -e "\n${GREEN}Step ${CURRENT_STEP}: $1${NC}"
    echo "========================================"
}

# Check prerequisites
check_prerequisites() {
    start_step "Checking prerequisites"

    local required_commands=("git" "docker" "npm" "jq")

    for cmd in "${required_commands[@]}"; do
        if ! command -v "$cmd" >/dev/null 2>&1; then
            log_error "$cmd is not installed"
            exit 1
        fi
    done

    # Check Node.js version
    local node_version=$(node --version | sed 's/v//')
    local required_version="14.0.0"

    if [[ "$(printf '%s\n' "$required_version" "$node_version" | sort -V | head -n1)" != "$required_version" ]]; then
        log_error "Node.js version $node_version is less than required $required_version"
        exit 1
    fi

    log_info "All prerequisites met"
}

# Run linting
run_lint() {
    start_step "Running linters"

    # JavaScript/TypeScript linting
    if [[ -f "package.json" ]]; then
        if grep -q '"lint"' package.json; then
            npm run lint || {
                log_error "Linting failed"
                exit 1
            }
        fi
    fi

    # Shell script linting
    if command -v shellcheck >/dev/null 2>&1; then
        find . -name "*.sh" -type f -print0 |
            xargs -0 shellcheck || {
                log_warn "Shell linting found issues"
            }
    fi

    # Python linting
    if [[ -f "requirements.txt" ]] && command -v pylint >/dev/null 2>&1; then
        find . -name "*.py" -type f -exec pylint {} \; || {
            log_warn "Python linting found issues"
        }
    fi

    log_info "Linting completed"
}

# Run tests
run_tests() {
    start_step "Running tests"

    # Unit tests
    if [[ -f "package.json" ]] && grep -q '"test"' package.json; then
        npm test || {
            log_error "Unit tests failed"
            exit 1
        }
    fi

    # Integration tests
    if [[ -d "tests/integration" ]]; then
        log_info "Running integration tests..."
        ./tests/integration/run.sh || {
            log_error "Integration tests failed"
            exit 1
        }
    fi

    # Coverage report
    if [[ -f "coverage/lcov.info" ]]; then
        local coverage=$(awk -F: '/^SF:/ {files++} /^DA:.*,0$/ {uncovered++} /^DA:.*,[1-9]/ {covered++} END {print int(covered/(covered+uncovered)*100)}' coverage/lcov.info)
        log_info "Code coverage: ${coverage}%"

        if (( coverage < 80 )); then
            log_warn "Code coverage is below 80%"
        fi
    fi
}

# Build application
build_application() {
    start_step "Building application"

    # Clean build directory
    rm -rf "$BUILD_DIR"
    mkdir -p "$BUILD_DIR"

    # Node.js build
    if [[ -f "package.json" ]]; then
        npm ci --production=false
        npm run build

        # Copy build artifacts
        if [[ -d "dist" ]]; then
            cp -r dist/* "$BUILD_DIR/"
        fi
    fi

    # Generate build info
    cat > "$BUILD_DIR/build-info.json" << EOF
{
    "version": "$(cat VERSION 2>/dev/null || echo '0.0.0')",
    "commit": "${GIT_COMMIT}",
    "branch": "${GIT_BRANCH}",
    "timestamp": "$(date -u +"%Y-%m-%dT%H:%M:%SZ")",
    "builder": "${USER}@$(hostname)"
}
EOF

    log_info "Build completed"
}

# Build Docker image
build_docker() {
    start_step "Building Docker image"

    # Build image
    docker build \
        --build-arg GIT_COMMIT="${GIT_COMMIT}" \
        --build-arg BUILD_DATE="$(date -u +"%Y-%m-%dT%H:%M:%SZ")" \
        -t "${DOCKER_IMAGE}" \
        -f Dockerfile \
        .

    # Tag for environment
    docker tag "${DOCKER_IMAGE}" "${DOCKER_REGISTRY}/app:${DEPLOY_ENV}"

    # Security scan
    if command -v trivy >/dev/null 2>&1; then
        log_info "Running security scan..."
        trivy image --severity HIGH,CRITICAL "${DOCKER_IMAGE}" || {
            log_warn "Security vulnerabilities found"
        }
    fi

    log_info "Docker build completed"
}

# Deploy to environment
deploy() {
    start_step "Deploying to ${DEPLOY_ENV}"

    case "$DEPLOY_ENV" in
        development)
            deploy_development
            ;;
        staging)
            deploy_staging
            ;;
        production)
            deploy_production
            ;;
        *)
            log_error "Unknown environment: $DEPLOY_ENV"
            exit 1
            ;;
    esac

    log_info "Deployment completed"
}

# Deploy to development
deploy_development() {
    log_info "Deploying to development environment..."

    # Push to registry
    docker push "${DOCKER_IMAGE}"
    docker push "${DOCKER_REGISTRY}/app:development"

    # Update development server
    ssh dev-server << EOF
        docker pull ${DOCKER_REGISTRY}/app:development
        docker stop app || true
        docker rm app || true
        docker run -d \
            --name app \
            --restart unless-stopped \
            -p 3000:3000 \
            -e NODE_ENV=development \
            ${DOCKER_REGISTRY}/app:development
EOF
}

# Deploy to staging
deploy_staging() {
    log_info "Deploying to staging environment..."

    # Kubernetes deployment
    kubectl --context=staging set image \
        deployment/app \
        app="${DOCKER_IMAGE}" \
        --record

    # Wait for rollout
    kubectl --context=staging rollout status \
        deployment/app \
        --timeout=5m
}

# Deploy to production
deploy_production() {
    log_info "Deploying to production environment..."

    # Require confirmation
    read -p "Are you sure you want to deploy to production? (yes/no): " confirm
    [[ "$confirm" == "yes" ]] || {
        log_warn "Production deployment cancelled"
        exit 0
    }

    # Blue-green deployment
    local current_color=$(kubectl --context=production get service app -o json | jq -r '.spec.selector.color')
    local new_color=$([[ "$current_color" == "blue" ]] && echo "green" || echo "blue")

    log_info "Deploying to $new_color environment..."

    # Deploy to inactive color
    kubectl --context=production set image \
        deployment/app-${new_color} \
        app="${DOCKER_IMAGE}"

    # Wait for rollout
    kubectl --context=production rollout status \
        deployment/app-${new_color} \
        --timeout=10m

    # Run smoke tests
    log_info "Running smoke tests..."
    ./tests/smoke/run.sh "https://${new_color}.app.company.com" || {
        log_error "Smoke tests failed"
        kubectl --context=production rollout undo deployment/app-${new_color}
        exit 1
    }

    # Switch traffic
    kubectl --context=production patch service app \
        -p '{"spec":{"selector":{"color":"'${new_color}'"}}}'

    log_info "Production deployment successful"
}

# Run smoke tests
run_smoke_tests() {
    start_step "Running smoke tests"

    local app_url="${1:-http://localhost:3000}"

    # Health check
    if ! curl -sf "${app_url}/health" > /dev/null; then
        log_error "Health check failed"
        return 1
    fi

    # API tests
    local api_response=$(curl -sf "${app_url}/api/version")
    local api_version=$(echo "$api_response" | jq -r '.version')

    if [[ "$api_version" != "$(cat VERSION)" ]]; then
        log_error "API version mismatch"
        return 1
    fi

    log_info "Smoke tests passed"
}

# Rollback deployment
rollback() {
    start_step "Rolling back deployment"

    case "$DEPLOY_ENV" in
        staging|production)
            kubectl --context="${DEPLOY_ENV}" rollout undo deployment/app
            kubectl --context="${DEPLOY_ENV}" rollout status deployment/app
            ;;
        *)
            log_error "Rollback not supported for $DEPLOY_ENV"
            exit 1
            ;;
    esac

    log_info "Rollback completed"
}

# Generate report
generate_report() {
    start_step "Generating CI/CD report"

    local report_file="cicd-report-${GIT_COMMIT}.html"

    cat > "$report_file" << EOF
<!DOCTYPE html>
<html>
<head>
    <title>CI/CD Report - ${GIT_COMMIT}</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        h1 { color: #333; }
        .success { color: green; }
        .failure { color: red; }
        .warning { color: orange; }
        table { border-collapse: collapse; width: 100%; }
        th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
        th { background-color: #f2f2f2; }
    </style>
</head>
<body>
    <h1>CI/CD Pipeline Report</h1>
    <h2>Build Information</h2>
    <table>
        <tr><th>Property</th><th>Value</th></tr>
        <tr><td>Commit</td><td>${GIT_COMMIT}</td></tr>
        <tr><td>Branch</td><td>${GIT_BRANCH}</td></tr>
        <tr><td>Environment</td><td>${DEPLOY_ENV}</td></tr>
        <tr><td>Timestamp</td><td>$(date)</td></tr>
        <tr><td>Builder</td><td>${USER}@$(hostname)</td></tr>
    </table>

    <h2>Pipeline Steps</h2>
    <ol>
EOF

    for step in "${STEPS[@]}"; do
        echo "        <li>$step</li>" >> "$report_file"
    done

    cat >> "$report_file" << EOF
    </ol>
</body>
</html>
EOF

    log_info "Report generated: $report_file"
}

# Main pipeline execution
main() {
    log_info "Starting CI/CD pipeline for ${DEPLOY_ENV} environment"

    # Trap errors
    trap 'log_error "Pipeline failed at step ${CURRENT_STEP}: ${STEPS[$CURRENT_STEP-1]:-Unknown}"; exit 1' ERR

    # Execute pipeline
    check_prerequisites
    run_lint
    run_tests
    build_application
    build_docker
    deploy
    run_smoke_tests "${DEPLOY_ENV}"
    generate_report

    log_info "CI/CD pipeline completed successfully!"
}

# Parse command line arguments
case "${2:-}" in
    rollback)
        rollback
        ;;
    *)
        main "$@"
        ;;
esac
```

These real-world scripts demonstrate production-ready patterns including proper error handling, logging, monitoring, and deployment strategies. They show how theory translates into practice when dealing with actual systems that need to be reliable, maintainable, and scalable.

---

*Next Chapter: Zsh Fundamentals - Beyond Bash (Where Arrays Start at 1 and Nobody Knows Why)*