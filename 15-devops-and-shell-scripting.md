# Chapter 15: DevOps and Shell Scripting

> "Infrastructure as Code? More like Infrastructure as Bash Scripts held together with environment variables and hope." - Every SRE Team

In 2025, DevOps has evolved from "developers who know ops" to "everyone frantically writing YAML while shell scripts do the actual work." This chapter covers how shell scripting powers modern DevOps, from container orchestration to cloud automation, and why every Kubernetes manifest eventually calls a bash script.

## Container Orchestration: Docker and Beyond

### Docker Automation

```bash
#!/usr/bin/env bash
# docker_automation.sh - Making containers behave

set -euo pipefail

# Docker build with proper tagging
docker_build() {
    local app_name="${1:-myapp}"
    local version="${2:-latest}"
    local git_commit=$(git rev-parse --short HEAD)
    local build_date=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

    # Multi-stage build with cache optimization
    docker build \
        --target production \
        --cache-from "${app_name}:cache" \
        --build-arg VERSION="${version}" \
        --build-arg GIT_COMMIT="${git_commit}" \
        --build-arg BUILD_DATE="${build_date}" \
        --label "version=${version}" \
        --label "git.commit=${git_commit}" \
        --label "build.date=${build_date}" \
        --tag "${app_name}:${version}" \
        --tag "${app_name}:${git_commit}" \
        --tag "${app_name}:latest" \
        .

    # Save cache layers
    docker tag "${app_name}:latest" "${app_name}:cache"
}

# Docker health check wrapper
docker_health_check() {
    local container="$1"
    local max_attempts="${2:-30}"
    local delay="${3:-2}"

    echo "Waiting for container $container to be healthy..."

    for ((i=1; i<=max_attempts; i++)); do
        if docker inspect --format='{{.State.Health.Status}}' "$container" 2>/dev/null | grep -q "healthy"; then
            echo "Container $container is healthy!"
            return 0
        fi

        echo "Attempt $i/$max_attempts: Container not healthy yet..."
        sleep "$delay"
    done

    echo "Container $container failed to become healthy"
    docker logs "$container"
    return 1
}

# Docker compose wrapper with environment management
docker_compose_deploy() {
    local env="${1:-development}"
    local compose_files=("-f" "docker-compose.yml")

    # Layer compose files based on environment
    [[ -f "docker-compose.${env}.yml" ]] && compose_files+=("-f" "docker-compose.${env}.yml")
    [[ -f "docker-compose.override.yml" ]] && compose_files+=("-f" "docker-compose.override.yml")

    # Set environment file
    export COMPOSE_ENV_FILES=".env,.env.${env},.env.local"

    # Deploy with zero-downtime
    docker compose "${compose_files[@]}" up -d --remove-orphans --force-recreate

    # Wait for services
    docker compose "${compose_files[@]}" ps --format json | \
        jq -r '.[].Name' | \
        while read -r container; do
            docker_health_check "$container"
        done
}

# Container resource monitoring
monitor_containers() {
    while true; do
        clear
        echo "Container Resource Usage - $(date)"
        echo "================================================"

        docker stats --no-stream --format \
            "table {{.Container}}\t{{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}\t{{.BlockIO}}"

        # Alert on high resource usage
        docker stats --no-stream --format "{{.Name}}|{{.CPUPerc}}|{{.MemPerc}}" | \
            while IFS='|' read -r name cpu mem; do
                cpu_val=${cpu%\%}
                mem_val=${mem%\%}

                if (( $(echo "$cpu_val > 80" | bc -l) )); then
                    send_alert "High CPU usage: $name is using ${cpu}"
                fi

                if (( $(echo "$mem_val > 90" | bc -l) )); then
                    send_alert "High memory usage: $name is using ${mem}"
                fi
            done

        sleep 5
    done
}

# Docker cleanup
docker_cleanup() {
    echo "Cleaning up Docker resources..."

    # Remove stopped containers
    docker container prune -f

    # Remove unused images
    docker image prune -af --filter "until=24h"

    # Remove unused volumes (careful!)
    docker volume prune -f

    # Remove unused networks
    docker network prune -f

    # Clean build cache
    docker builder prune -af --filter "until=24h"

    # Show disk usage
    docker system df
}

# Multi-arch builds
docker_build_multiarch() {
    local app_name="$1"
    local platforms="linux/amd64,linux/arm64,linux/arm/v7"

    # Setup buildx
    docker buildx create --name multiarch --use
    docker buildx inspect --bootstrap

    # Build and push multi-arch image
    docker buildx build \
        --platform "$platforms" \
        --tag "${app_name}:latest" \
        --push \
        .

    docker buildx rm multiarch
}
```

### Kubernetes Automation

```bash
#!/usr/bin/env bash
# kubernetes_automation.sh - K8s without the tears

# Kubernetes deployment with rollout status
k8s_deploy() {
    local namespace="${1:-default}"
    local deployment="${2:-app}"
    local image="${3:-app:latest}"
    local timeout="${4:-300}"

    echo "Deploying $image to $deployment in namespace $namespace"

    # Update deployment image
    kubectl set image "deployment/$deployment" \
        "$deployment=$image" \
        --namespace="$namespace" \
        --record

    # Wait for rollout
    if kubectl rollout status "deployment/$deployment" \
        --namespace="$namespace" \
        --timeout="${timeout}s"; then
        echo "Deployment successful!"

        # Show pod status
        kubectl get pods \
            --namespace="$namespace" \
            --selector="app=$deployment" \
            --output=wide
    else
        echo "Deployment failed! Rolling back..."
        kubectl rollout undo "deployment/$deployment" \
            --namespace="$namespace"
        return 1
    fi
}

# Blue-green deployment
k8s_blue_green_deploy() {
    local namespace="$1"
    local app="$2"
    local new_image="$3"

    # Determine current color
    local current_color=$(kubectl get service "$app" \
        --namespace="$namespace" \
        --output=jsonpath='{.spec.selector.color}')

    local new_color=$([[ "$current_color" == "blue" ]] && echo "green" || echo "blue")

    echo "Current: $current_color, Deploying to: $new_color"

    # Deploy to new color
    kubectl set image "deployment/$app-$new_color" \
        "$app=$new_image" \
        --namespace="$namespace"

    # Wait for new deployment
    kubectl rollout status "deployment/$app-$new_color" \
        --namespace="$namespace"

    # Run smoke tests
    if run_smoke_tests "$namespace" "$app-$new_color"; then
        # Switch service to new color
        kubectl patch service "$app" \
            --namespace="$namespace" \
            --patch '{"spec":{"selector":{"color":"'$new_color'"}}}'

        echo "Switched traffic to $new_color"

        # Scale down old deployment
        kubectl scale "deployment/$app-$current_color" \
            --replicas=0 \
            --namespace="$namespace"
    else
        echo "Smoke tests failed, keeping $current_color"
        return 1
    fi
}

# Canary deployment
k8s_canary_deploy() {
    local namespace="$1"
    local app="$2"
    local new_image="$3"
    local canary_percentage="${4:-10}"

    # Create canary deployment
    cat << EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ${app}-canary
  namespace: ${namespace}
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ${app}
      version: canary
  template:
    metadata:
      labels:
        app: ${app}
        version: canary
    spec:
      containers:
      - name: ${app}
        image: ${new_image}
EOF

    # Wait for canary
    kubectl rollout status "deployment/${app}-canary" \
        --namespace="$namespace"

    # Adjust traffic split using service mesh (Istio example)
    cat << EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: ${app}
  namespace: ${namespace}
spec:
  http:
  - match:
    - headers:
        canary:
          exact: "true"
    route:
    - destination:
        host: ${app}
        subset: canary
      weight: 100
  - route:
    - destination:
        host: ${app}
        subset: stable
      weight: $((100 - canary_percentage))
    - destination:
        host: ${app}
        subset: canary
      weight: ${canary_percentage}
EOF

    echo "Canary deployment active with ${canary_percentage}% traffic"
}

# Kubernetes secret management
k8s_secret_management() {
    local namespace="$1"
    local secret_name="$2"

    # Create secret from environment variables
    kubectl create secret generic "$secret_name" \
        --namespace="$namespace" \
        --from-env-file=.env \
        --dry-run=client \
        --output=yaml | \
        kubectl apply -f -

    # Rotate secrets
    rotate_secret() {
        local old_secret="${secret_name}"
        local new_secret="${secret_name}-$(date +%s)"

        # Create new secret
        kubectl create secret generic "$new_secret" \
            --namespace="$namespace" \
            --from-env-file=.env.new

        # Update deployments to use new secret
        kubectl get deployments \
            --namespace="$namespace" \
            --output=json | \
            jq -r '.items[].metadata.name' | \
            while read -r deployment; do
                kubectl set env "deployment/$deployment" \
                    --namespace="$namespace" \
                    --from="secret/${new_secret}"
            done

        # Wait for rollout
        kubectl rollout status deployment \
            --namespace="$namespace"

        # Delete old secret
        kubectl delete secret "$old_secret" \
            --namespace="$namespace"
    }
}

# Kubernetes debugging helper
k8s_debug() {
    local namespace="${1:-default}"
    local pod="${2}"

    if [[ -z "$pod" ]]; then
        # Interactive pod selection
        pod=$(kubectl get pods \
            --namespace="$namespace" \
            --output=jsonpath='{.items[*].metadata.name}' | \
            tr ' ' '\n' | \
            fzf --header="Select pod to debug")
    fi

    # Create debug container
    kubectl debug "$pod" \
        --namespace="$namespace" \
        --image=nicolaka/netshoot \
        --target="$pod" \
        -it \
        -- /bin/bash
}
```

## CI/CD Pipeline Integration

### GitHub Actions Integration

```bash
#!/usr/bin/env bash
# github_actions.sh - CI/CD with GitHub Actions

# Self-updating GitHub Action workflow
generate_github_action() {
    cat << 'EOF' > .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [16.x, 18.x, 20.x]

    steps:
    - uses: actions/checkout@v3

    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'

    - name: Install dependencies
      run: npm ci

    - name: Run tests
      run: |
        npm run lint
        npm run test:ci
        npm run test:e2e

    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage/lcov.info

  build:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
    - uses: actions/checkout@v3

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2

    - name: Log in to Container Registry
      uses: docker/login-action@v2
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    - name: Extract metadata
      id: meta
      uses: docker/metadata-action@v4
      with:
        images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}

    - name: Build and push Docker image
      uses: docker/build-push-action@v4
      with:
        context: .
        platforms: linux/amd64,linux/arm64
        push: true
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
    - uses: actions/checkout@v3

    - name: Deploy to Kubernetes
      env:
        KUBE_CONFIG: ${{ secrets.KUBE_CONFIG }}
      run: |
        echo "$KUBE_CONFIG" | base64 -d > kubeconfig
        export KUBECONFIG=$(pwd)/kubeconfig

        ./scripts/deploy.sh production
EOF
}

# GitLab CI integration
generate_gitlab_ci() {
    cat << 'EOF' > .gitlab-ci.yml
stages:
  - test
  - build
  - deploy

variables:
  DOCKER_DRIVER: overlay2
  DOCKER_TLS_CERTDIR: "/certs"

test:
  stage: test
  image: node:18
  script:
    - npm ci
    - npm run lint
    - npm run test:ci
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml

build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - docker tag $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA $CI_REGISTRY_IMAGE:latest
    - docker push $CI_REGISTRY_IMAGE:latest

deploy:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl set image deployment/app app=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  only:
    - main
EOF
}

# Jenkins pipeline script
generate_jenkinsfile() {
    cat << 'EOF' > Jenkinsfile
pipeline {
    agent any

    environment {
        DOCKER_REGISTRY = 'registry.company.com'
        DOCKER_CREDENTIALS = credentials('docker-registry')
        KUBE_CREDENTIALS = credentials('kubernetes')
    }

    stages {
        stage('Test') {
            steps {
                sh '''
                    npm ci
                    npm run lint
                    npm run test:ci
                '''
            }
        }

        stage('Build') {
            steps {
                script {
                    docker.build("${DOCKER_REGISTRY}/app:${env.BUILD_NUMBER}")
                }
            }
        }

        stage('Push') {
            steps {
                script {
                    docker.withRegistry("https://${DOCKER_REGISTRY}", DOCKER_CREDENTIALS) {
                        docker.image("${DOCKER_REGISTRY}/app:${env.BUILD_NUMBER}").push()
                        docker.image("${DOCKER_REGISTRY}/app:${env.BUILD_NUMBER}").push('latest')
                    }
                }
            }
        }

        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                withCredentials([file(credentialsId: 'kubernetes', variable: 'KUBECONFIG')]) {
                    sh '''
                        kubectl set image deployment/app app=${DOCKER_REGISTRY}/app:${BUILD_NUMBER}
                        kubectl rollout status deployment/app
                    '''
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        success {
            slackSend(color: 'good', message: "Build ${env.BUILD_NUMBER} succeeded")
        }
        failure {
            slackSend(color: 'danger', message: "Build ${env.BUILD_NUMBER} failed")
        }
    }
}
EOF
}
```

## Infrastructure as Code

### Terraform Automation

```bash
#!/usr/bin/env bash
# terraform_automation.sh - IaC automation

# Terraform wrapper with state locking
terraform_apply() {
    local environment="${1:-development}"
    local auto_approve="${2:-false}"

    # Initialize backend
    terraform init \
        -backend-config="environments/${environment}/backend.tfvars" \
        -reconfigure

    # Workspace management
    terraform workspace select "$environment" || \
        terraform workspace new "$environment"

    # Plan
    terraform plan \
        -var-file="environments/${environment}/terraform.tfvars" \
        -out="${environment}.tfplan"

    # Apply with approval
    if [[ "$auto_approve" == "true" ]]; then
        terraform apply "${environment}.tfplan"
    else
        terraform apply "${environment}.tfplan"
    fi

    # Save outputs
    terraform output -json > "outputs-${environment}.json"
}

# Terraform drift detection
detect_terraform_drift() {
    local environment="$1"

    terraform init -backend-config="environments/${environment}/backend.tfvars"
    terraform workspace select "$environment"

    # Check for drift
    if terraform plan -detailed-exitcode \
        -var-file="environments/${environment}/terraform.tfvars" \
        > /dev/null; then
        echo "No drift detected"
        return 0
    else
        echo "Drift detected in $environment!"

        # Generate drift report
        terraform plan \
            -var-file="environments/${environment}/terraform.tfvars" \
            -no-color > "drift-report-${environment}.txt"

        # Send alert
        send_alert "Terraform drift detected in $environment" \
            "$(cat drift-report-${environment}.txt)"

        return 1
    fi
}

# Terraform cost estimation
estimate_terraform_cost() {
    local plan_file="$1"

    # Use Infracost for cost estimation
    infracost breakdown \
        --path . \
        --terraform-plan-flags "-var-file=terraform.tfvars" \
        --format json \
        --out-file cost-estimate.json

    # Parse and display costs
    jq -r '.projects[0].breakdown.totalMonthlyCost' cost-estimate.json
}
```

### Ansible Automation

```bash
#!/usr/bin/env bash
# ansible_automation.sh - Configuration management

# Ansible playbook runner with vault
run_ansible_playbook() {
    local playbook="$1"
    local inventory="${2:-inventory/production}"
    local tags="${3:-all}"
    local vault_password_file=".vault_pass"

    # Check prerequisites
    [[ -f "$playbook" ]] || die "Playbook not found: $playbook"
    [[ -f "$inventory" ]] || die "Inventory not found: $inventory"

    # Decrypt vault password
    if [[ -f "$vault_password_file.gpg" ]]; then
        gpg --quiet --batch --decrypt "$vault_password_file.gpg" > "$vault_password_file"
        trap "rm -f $vault_password_file" EXIT
    fi

    # Run playbook
    ansible-playbook \
        -i "$inventory" \
        --tags "$tags" \
        --vault-password-file "$vault_password_file" \
        --diff \
        "$playbook"
}

# Dynamic inventory generator
generate_dynamic_inventory() {
    local cloud_provider="${1:-aws}"

    case "$cloud_provider" in
        aws)
            aws ec2 describe-instances \
                --query 'Reservations[*].Instances[*].[PrivateIpAddress,Tags[?Key==`Name`].Value|[0],State.Name]' \
                --output json | \
                jq -r '.[][] | select(.[2] == "running") | {(.[1]): {"ansible_host": .[0]}}' | \
                jq -s 'add | {"all": {"hosts": .}}'
            ;;
        gcp)
            gcloud compute instances list --format=json | \
                jq -r '.[] | {(.name): {"ansible_host": .networkInterfaces[0].networkIP}}'
            ;;
        azure)
            az vm list --show-details --query "[?powerState=='VM running']" | \
                jq -r '.[] | {(.name): {"ansible_host": .privateIps}}'
            ;;
    esac
}

# Ansible fact caching
setup_fact_caching() {
    cat << 'EOF' > ansible.cfg
[defaults]
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 86400

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
pipelining = True
EOF
}
```

## Cloud Provider Automation

### AWS Automation

```bash
#!/usr/bin/env bash
# aws_automation.sh - AWS CLI automation

# EC2 instance management
manage_ec2_instances() {
    local action="$1"
    local environment="${2:-development}"

    case "$action" in
        start)
            aws ec2 start-instances \
                --instance-ids $(aws ec2 describe-instances \
                    --filters "Name=tag:Environment,Values=$environment" \
                    --query 'Reservations[*].Instances[*].InstanceId' \
                    --output text)
            ;;
        stop)
            aws ec2 stop-instances \
                --instance-ids $(aws ec2 describe-instances \
                    --filters "Name=tag:Environment,Values=$environment" \
                    --query 'Reservations[*].Instances[*].InstanceId' \
                    --output text)
            ;;
        status)
            aws ec2 describe-instances \
                --filters "Name=tag:Environment,Values=$environment" \
                --query 'Reservations[*].Instances[*].[InstanceId,State.Name,Tags[?Key==`Name`].Value|[0]]' \
                --output table
            ;;
    esac
}

# S3 backup automation
s3_backup() {
    local source_dir="$1"
    local bucket="$2"
    local prefix="$(date +%Y/%m/%d)"

    # Sync with versioning
    aws s3 sync \
        "$source_dir" \
        "s3://${bucket}/${prefix}/" \
        --delete \
        --exclude "*.tmp" \
        --exclude ".git/*" \
        --storage-class GLACIER_IR

    # Create lifecycle policy
    aws s3api put-bucket-lifecycle-configuration \
        --bucket "$bucket" \
        --lifecycle-configuration file:///dev/stdin << EOF
{
    "Rules": [{
        "Id": "DeleteOldBackups",
        "Status": "Enabled",
        "Expiration": {
            "Days": 90
        },
        "NoncurrentVersionExpiration": {
            "NoncurrentDays": 30
        }
    }]
}
EOF
}

# Lambda deployment
deploy_lambda() {
    local function_name="$1"
    local zip_file="$2"

    # Package dependencies
    pip install -r requirements.txt -t .
    zip -r "$zip_file" . -x "*.git*"

    # Deploy or update
    if aws lambda get-function --function-name "$function_name" 2>/dev/null; then
        aws lambda update-function-code \
            --function-name "$function_name" \
            --zip-file "fileb://${zip_file}"
    else
        aws lambda create-function \
            --function-name "$function_name" \
            --runtime python3.9 \
            --role "arn:aws:iam::${AWS_ACCOUNT_ID}:role/lambda-role" \
            --handler index.handler \
            --zip-file "fileb://${zip_file}" \
            --timeout 60 \
            --memory-size 256
    fi

    # Update environment variables
    aws lambda update-function-configuration \
        --function-name "$function_name" \
        --environment "Variables={$(env | grep '^APP_' | tr '\n' ',' | sed 's/,$//')}"
}
```

## Monitoring and Observability

### Prometheus/Grafana Integration

```bash
#!/usr/bin/env bash
# monitoring.sh - Observability automation

# Custom metrics exporter
create_metrics_exporter() {
    cat << 'EOF' > metrics_exporter.sh
#!/usr/bin/env bash

# Expose metrics in Prometheus format
while true; do
    {
        echo "# HELP system_load System load average"
        echo "# TYPE system_load gauge"
        echo "system_load{period=\"1m\"} $(uptime | awk -F'load average:' '{print $2}' | awk '{print $1}' | tr -d ',')"

        echo "# HELP disk_usage_percent Disk usage percentage"
        echo "# TYPE disk_usage_percent gauge"
        df -h | tail -n +2 | while read fs size used avail percent mount; do
            percent_value=${percent%\%}
            echo "disk_usage_percent{mount=\"$mount\",filesystem=\"$fs\"} $percent_value"
        done

        echo "# HELP memory_usage_percent Memory usage percentage"
        echo "# TYPE memory_usage_percent gauge"
        free | grep Mem | awk '{print "memory_usage_percent " ($3/$2) * 100.0}'

    } | nc -l -p 9100 -q 1
done
EOF
    chmod +x metrics_exporter.sh
}

# Log aggregation setup
setup_log_aggregation() {
    # Fluentd configuration
    cat << 'EOF' > fluent.conf
<source>
  @type tail
  path /var/log/app/*.log
  pos_file /var/log/td-agent/app.log.pos
  tag app.logs
  <parse>
    @type json
  </parse>
</source>

<filter app.**>
  @type record_transformer
  <record>
    hostname ${hostname}
    environment ${ENV}
  </record>
</filter>

<match app.**>
  @type elasticsearch
  host elasticsearch.local
  port 9200
  logstash_format true
  logstash_prefix app
  buffer_type file
  buffer_path /var/log/td-agent/buffer/
  flush_interval 10s
</match>
EOF

    # Start Fluentd
    td-agent -c fluent.conf
}

# Alert rules generator
generate_alert_rules() {
    cat << 'EOF' > alerts.yml
groups:
- name: infrastructure
  interval: 30s
  rules:
  - alert: HighCPUUsage
    expr: 100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
    for: 5m
    annotations:
      summary: "High CPU usage on {{ $labels.instance }}"
      description: "CPU usage is above 80% (current value: {{ $value }}%)"

  - alert: HighMemoryUsage
    expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 90
    for: 5m
    annotations:
      summary: "High memory usage on {{ $labels.instance }}"
      description: "Memory usage is above 90% (current value: {{ $value }}%)"

  - alert: DiskSpaceLow
    expr: (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100 < 10
    for: 5m
    annotations:
      summary: "Low disk space on {{ $labels.instance }}"
      description: "Disk space is below 10% (current value: {{ $value }}%)"

  - alert: ServiceDown
    expr: up == 0
    for: 1m
    annotations:
      summary: "Service down: {{ $labels.job }}"
      description: "{{ $labels.instance }} of job {{ $labels.job }} has been down for more than 1 minute."
EOF
}
```

DevOps and shell scripting in 2025: where everything is containerized, orchestrated, and monitored, but somehow a bash script still holds it all together. Master these patterns, and you'll be the person everyone calls when the YAML stops working and someone needs to actually fix something.

---

*Next Chapter: Data Engineering with Shells (Processing Terabytes with Pipes and Prayer)*