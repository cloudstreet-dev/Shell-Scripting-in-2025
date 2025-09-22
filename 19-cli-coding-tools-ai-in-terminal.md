# Chapter 18: CLI Coding Tools - When AI Moved Into Your Terminal

> "In 2025, pair programming means you, your rubber duck, and three different AI assistants arguing about semicolons." - Every Developer Now

Remember when the terminal was just for running commands? Those were simpler times. Now your terminal has more AI assistants than a tech conference panel, and they're all eager to help you write code, fix bugs, and question your architectural decisions.

## The AI Invasion of the Command Line

It started innocently enough. GitHub Copilot in your IDE. ChatGPT in your browser. Then someone had the brilliant idea: "What if we put AI... in the terminal?" And thus began the era of having philosophical debates about code quality with a CLI tool at 2 AM.

## Claude Code: The Thoughtful Assistant

Claude Code is like that colleague who actually reads the documentation before suggesting changes. It's Anthropic's official CLI that brings Claude directly into your terminal.

### Installation and Setup

```bash
# The modern way (if you're on the right OS)
brew install claude-code  # macOS life

# Or the universal way
npm install -g claude-code

# First time setup
claude-code auth
# Follow the OAuth dance
```

### Real-World Claude Code Usage

```bash
# Basic code generation
claude-code "write a function to validate email addresses in Python"

# Context-aware assistance
claude-code --context . "refactor this function to use async/await"

# The mind-reader mode
claude-code --file app.js "explain what this code does"

# Debugging assistance
claude-code --error "$(npm test 2>&1)" "help me fix these test failures"
```

### Claude Code Shell Integration

```bash
# Add to your .bashrc/.zshrc for maximum power
alias cc='claude-code'
alias explain='claude-code --explain'
alias fix='claude-code --fix'
alias refactor='claude-code --refactor'

# The "I'm too lazy to think" function
wtf() {
    claude-code "$(history | tail -20)" \
        "I'm trying to $1. What command should I use?"
}

# The "fix my last command" helper
unfuck() {
    claude-code "$(history | tail -2 | head -1)" \
        "This command failed. What's the correct version?"
}
```

### Advanced Claude Code Patterns

```bash
#!/bin/bash
# claude-review.sh - AI code review before commit

review_changes() {
    local diff=$(git diff --staged)

    if [ -z "$diff" ]; then
        echo "No staged changes to review"
        return 1
    fi

    claude-code --review << EOF
Review these changes for:
1. Security issues
2. Performance problems
3. Code style violations
4. Potential bugs

Changes:
$diff
EOF
}

# Git hook integration
# .git/hooks/pre-commit
#!/bin/bash
echo "Running AI review..."
claude-review.sh || {
    echo "AI review found issues. Commit anyway? (y/n)"
    read -r response
    [ "$response" = "y" ] || exit 1
}
```

## Codex CLI: The GitHub Copilot's Terminal Cousin

Before it evolved into other things, OpenAI's Codex had its own CLI. While the original Codex API is deprecated, its spiritual successors live on.

### Modern OpenAI CLI Tools

```bash
# Using the OpenAI CLI
pip install openai-cli

# Configure with your API key
export OPENAI_API_KEY="sk-..."

# Generate code
openai codegen "create a bash script that monitors CPU usage"

# Explain code
cat complex_script.sh | openai explain

# The "translate this" pattern
openai translate --from python --to rust < script.py
```

### Building Your Own Codex-Style CLI

```bash
#!/bin/bash
# gpt-cli.sh - DIY AI coding assistant

gpt_complete() {
    local prompt="$1"
    local model="${2:-gpt-4}"

    curl -s https://api.openai.com/v1/chat/completions \
        -H "Authorization: Bearer $OPENAI_API_KEY" \
        -H "Content-Type: application/json" \
        -d "{
            \"model\": \"$model\",
            \"messages\": [{\"role\": \"user\", \"content\": \"$prompt\"}]
        }" | jq -r '.choices[0].message.content'
}

# Usage examples
code_review() {
    local file="$1"
    gpt_complete "Review this code for bugs and improvements: $(cat "$file")"
}

explain_error() {
    local error="$1"
    gpt_complete "Explain this error and how to fix it: $error"
}

generate_tests() {
    local file="$1"
    gpt_complete "Generate comprehensive tests for: $(cat "$file")"
}
```

## Gemini CLI: Google's Entry into Terminal AI

Google's Gemini brings the power of their AI to your command line with a focus on multi-modal capabilities.

### Gemini CLI Setup

```bash
# Install Gemini CLI
pip install google-gemini-cli

# Or if you're living dangerously
curl -sS https://get.gemini.google.com | bash

# Configure
gemini auth login
gemini config set model gemini-pro
```

### Gemini's Unique Features

```bash
# Multi-modal magic - analyze images from terminal
gemini analyze screenshot.png "what's wrong with this UI?"

# Code + Documentation generation
gemini generate \
    --code "REST API for todo app" \
    --docs "OpenAPI specification" \
    --tests "Jest test suite"

# The architectural advisor
gemini architect \
    --requirements "requirements.txt" \
    --constraints "must scale to 1M users" \
    --stack "Node.js, PostgreSQL"
```

### Gemini Shell Functions

```bash
# Add to your shell config
gemini_explain() {
    gemini explain --context "$(pwd)" "$@"
}

gemini_optimize() {
    local file="$1"
    gemini optimize \
        --performance \
        --readability \
        --input "$file" \
        --output "${file}.optimized"
}

# The "is this a good idea?" checker
gemini_sanity_check() {
    gemini review \
        --prompt "Is this a terrible idea? Be honest." \
        --code "$1"
}
```

## Cursor CLI: The VSCode-Terminal Hybrid

While primarily known as an IDE, Cursor's CLI tools deserve a mention for bridging the gap between terminal and editor.

```bash
# Cursor CLI commands
cursor open file.js          # Open in Cursor
cursor ai "fix the bug in line 42"
cursor chat "how do I implement OAuth?"
cursor explain --file complex.js
```

## GitHub Copilot CLI: Your Pair Programmer in the Terminal

GitHub's official CLI integration for Copilot brings autocomplete to your shell.

```bash
# Installation
gh extension install github/gh-copilot

# Setup
gh auth login
gh copilot config

# Usage
gh copilot suggest "find all files modified in the last week"
gh copilot explain "$(history | tail -1)"
```

### Copilot CLI Integration Patterns

```bash
# The lazy developer's dream
alias '??'='gh copilot suggest'
alias '?!'='gh copilot explain'

# Auto-suggest for common tasks
copilot_git() {
    gh copilot suggest "git command to $*"
}

copilot_docker() {
    gh copilot suggest "docker command to $*"
}

copilot_k8s() {
    gh copilot suggest "kubectl command to $*"
}
```

## The AI Tool Orchestra: Making Them Work Together

The real power comes from combining these tools:

```bash
#!/bin/bash
# ai-ensemble.sh - Use multiple AI tools for better results

analyze_code() {
    local file="$1"
    echo "=== Claude Code Analysis ==="
    claude-code --analyze "$file"

    echo -e "\n=== Gemini Security Review ==="
    gemini security-scan "$file"

    echo -e "\n=== GPT-4 Optimization Suggestions ==="
    gpt_complete "Suggest optimizations for: $(cat "$file")"
}

# The nuclear option: Ask everyone
consensus() {
    local question="$1"
    echo "Asking the AI council..."

    local claude_answer=$(claude-code "$question")
    local gemini_answer=$(gemini ask "$question")
    local gpt_answer=$(gpt_complete "$question")

    echo "Claude says: $claude_answer"
    echo "Gemini says: $gemini_answer"
    echo "GPT says: $gpt_answer"

    # Let them fight it out
    claude-code "Compare these answers and give the best solution:
        Claude: $claude_answer
        Gemini: $gemini_answer
        GPT: $gpt_answer"
}
```

## Building Your Own AI CLI Tool

Because why use existing tools when you can build your own?

```bash
#!/bin/bash
# myai.sh - Your personal AI assistant

# Configuration
AI_CONFIG_DIR="${HOME}/.myai"
AI_HISTORY_FILE="${AI_CONFIG_DIR}/history"
AI_CONTEXT_DIR="${AI_CONFIG_DIR}/context"

# Initialize
mkdir -p "$AI_CONFIG_DIR" "$AI_CONTEXT_DIR"

# Core functions
ai_query() {
    local provider="${AI_PROVIDER:-claude}"
    local prompt="$1"

    # Add context
    local context=$(gather_context)
    local full_prompt="Context: $context\n\nQuery: $prompt"

    case "$provider" in
        claude)
            claude-code "$full_prompt"
            ;;
        gemini)
            gemini ask "$full_prompt"
            ;;
        openai)
            gpt_complete "$full_prompt"
            ;;
        *)
            echo "Unknown provider: $provider" >&2
            return 1
            ;;
    esac

    # Log to history
    echo "$(date): $prompt" >> "$AI_HISTORY_FILE"
}

gather_context() {
    # Gather relevant context
    echo "PWD: $(pwd)"
    echo "Git Branch: $(git branch --show-current 2>/dev/null || echo 'not a git repo')"
    echo "Recent Commands: $(history | tail -5)"
    [ -f "package.json" ] && echo "Project: Node.js"
    [ -f "requirements.txt" ] && echo "Project: Python"
    [ -f "Cargo.toml" ] && echo "Project: Rust"
}

# Specialized commands
ai_debug() {
    local error="$1"
    ai_query "Debug this error: $error"
}

ai_optimize() {
    local file="$1"
    ai_query "Optimize this code for performance: $(cat "$file")"
}

ai_document() {
    local file="$1"
    ai_query "Write documentation for: $(cat "$file")"
}

ai_test() {
    local file="$1"
    ai_query "Write comprehensive tests for: $(cat "$file")"
}

# Interactive mode
ai_interactive() {
    echo "Entering AI interactive mode. Type 'exit' to quit."
    while true; do
        read -p "You: " input
        [ "$input" = "exit" ] && break
        echo "AI: $(ai_query "$input")"
    done
}

# Main
case "${1:-}" in
    debug) shift; ai_debug "$@" ;;
    optimize) shift; ai_optimize "$@" ;;
    document) shift; ai_document "$@" ;;
    test) shift; ai_test "$@" ;;
    interactive) ai_interactive ;;
    *) ai_query "$@" ;;
esac
```

## Shell Integration Best Practices

### 1. Smart Aliases

```bash
# .bashrc/.zshrc additions
alias ai='claude-code'
alias fix='claude-code --fix'
alias explain='claude-code --explain'
alias optimize='claude-code --optimize'

# Context-aware helpers
wtf() {
    claude-code "$(fc -ln -1)" "explain what this command does"
}

howto() {
    claude-code "how do I $* in $(basename "$SHELL")"
}

plz() {
    claude-code "write a command to $*" | sh
}
```

### 2. Git Integration

```bash
# .gitconfig
[alias]
    ai-commit = !claude-code "$(git diff --staged)" "write a commit message"
    ai-review = !claude-code "$(git diff)" "review these changes"
    ai-explain = !claude-code "$(git log -1 -p)" "explain this commit"
```

### 3. Error Handler Integration

```bash
# Automatic error explanation
trap 'claude-code "Explain error: $?"' ERR

# Better command not found handler
command_not_found_handler() {
    claude-code "I tried to run '$1' but it's not found. What should I use instead?"
}
```

## The AI Terminal Workflow of 2025

Here's how modern developers actually use these tools:

```bash
# Morning routine
$ claude-code "what did I work on yesterday"
> Based on your git history, you worked on authentication...

$ gemini analyze-todos
> You have 5 high-priority tasks...

# During development
$ vim feature.js
$ claude-code --watch feature.js  # Real-time suggestions

# Debugging
$ npm test
> 5 tests failed
$ claude-code --fix-tests

# Before commit
$ ai-review
> Found 3 potential issues...

# Documentation
$ claude-code --generate-docs src/
> Generated comprehensive documentation...

# End of day
$ claude-code "summarize what I accomplished today"
```

## The Pitfalls and Gotchas

### 1. The Over-Reliance Trap
```bash
# Bad: Blindly trusting AI
$ ai "rm all files older than 7 days"
$ eval $(ai "rm all files older than 7 days")  # DON'T DO THIS

# Good: Review first
$ ai "rm all files older than 7 days"
> find . -mtime +7 -type f -delete
$ # Review the command, understand it, then run it
```

### 2. The Context Explosion
```bash
# Too much context slows things down
claude-code --context "$(find . -type f -exec cat {} \;)" "fix the bug"

# Better: Targeted context
claude-code --context "src/auth.js" "fix the authentication bug"
```

### 3. The API Rate Limit Dance
```bash
# Implement rate limiting
ai_with_rate_limit() {
    local last_call_file="/tmp/ai_last_call"
    local min_interval=1

    if [ -f "$last_call_file" ]; then
        local last_call=$(cat "$last_call_file")
        local current_time=$(date +%s)
        local diff=$((current_time - last_call))

        if [ $diff -lt $min_interval ]; then
            sleep $((min_interval - diff))
        fi
    fi

    date +%s > "$last_call_file"
    ai_query "$@"
}
```

## Security Considerations

```bash
#!/bin/bash
# secure-ai-cli.sh - Security-conscious AI CLI usage

# Never send secrets to AI
sanitize_for_ai() {
    local input="$1"

    # Remove common secret patterns
    echo "$input" | \
        sed 's/api[_-]key[[:space:]]*=[[:space:]]*[^[:space:]]*/api_key=REDACTED/gi' | \
        sed 's/password[[:space:]]*=[[:space:]]*[^[:space:]]*/password=REDACTED/gi' | \
        sed 's/token[[:space:]]*=[[:space:]]*[^[:space:]]*/token=REDACTED/gi' | \
        sed 's/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}/email@redacted.com/g'
}

# Safe AI query
safe_ai_query() {
    local sanitized=$(sanitize_for_ai "$1")
    ai_query "$sanitized"
}

# Check for secrets before sending
check_for_secrets() {
    local input="$1"

    if echo "$input" | grep -qE '(api[_-]key|password|token|secret)'; then
        echo "Warning: Potential secrets detected. Continue? (y/n)" >&2
        read -r response
        [ "$response" = "y" ] || return 1
    fi
    return 0
}
```

## The Future of AI CLIs

What's coming next in the world of terminal AI:

```bash
# Coming soon (probably)
$ ai --autonomous "refactor the entire codebase"
> Are you sure? This will modify 247 files.

$ ai --pair-programming
> Starting collaborative session. I'll watch your keystrokes...

$ ai --rubber-duck
> I'm listening. Tell me about your bug...

$ ai --code-review @teammate
> Reviewing PR #42 with personality of @teammate...

$ ai --time-travel "what would Dijkstra say about this code?"
> "This is a mess. Here's why..."
```

## Performance Optimization

```bash
# Cache AI responses
AI_CACHE_DIR="${HOME}/.ai_cache"
mkdir -p "$AI_CACHE_DIR"

cached_ai_query() {
    local query="$1"
    local cache_key=$(echo -n "$query" | sha256sum | cut -d' ' -f1)
    local cache_file="${AI_CACHE_DIR}/${cache_key}"

    if [ -f "$cache_file" ]; then
        local age=$(($(date +%s) - $(stat -f%m "$cache_file" 2>/dev/null || stat -c%Y "$cache_file")))
        if [ $age -lt 3600 ]; then  # 1 hour cache
            cat "$cache_file"
            return 0
        fi
    fi

    local response=$(ai_query "$query")
    echo "$response" > "$cache_file"
    echo "$response"
}
```

The AI has successfully invaded your terminal. Resistance is futile, but at least it can help you fix that segfault.

---

*Next Chapter: Control Flow - If Then Else Your Way to Glory (Where Every Decision Has Consequences and Every Loop Has an Exit)*